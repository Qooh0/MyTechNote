---
title: "Qadiff Accountingで仕訳から試算表を検算する"
emoji: "📝"
type: "idea"
topics: ["zenn", "Qadiff Accounting", "techblog", "qadiff"]
published: true
---

# Qadiff Accountingで仕訳から試算表を検算する

「qadiff-accounting-core」は、Lean 4で実装した会計の計算エンジンです。呼び出し側が対象期間を選び、通貨と小数桁数、期首残高、その期間の仕訳を渡します。Coreは通貨ごとに期首残高と各仕訳の貸借を検証し、科目ごとの借方と貸方を集計して、「期首残高 + 借方合計 − 貸方合計」で期末残高を求めます。 [Coreの仕様](https://github.com/qadiff/qadiff-accounting-core/blob/main/docs/SPEC.md)

「calculate」はこの計算結果を返します。「check」には同じ帳簿と別システムの結果を一緒に渡します。Coreは帳簿から基準値を再計算し、科目・通貨ごとに期首残高、借方合計、貸方合計、期末残高を照合します。非ゼロの期末残高を並べた「carryForward」も比較します。 [計算と照合の構成](https://github.com/qadiff/qadiff-accounting-core/blob/main/docs/architecture.md)

システムのやりたいことを説明するために、架空の例を考えます。移行元の仕訳帳には、期中の現金売上が30円と記録されています。移行先の試算表では、現金の当期借方合計と売上の当期貸方合計が、ともに31円になっていたとします。

このとき、移行先の試算表は借方と貸方がともに31円でバランスしています。ちゃんと元の仕訳帳と試算表を突合していれば、1円のずれに気づきます。

これをC# SDKを使って検算してみましょう。Qadiff Accountingは、仕訳から試算表を作成し、別システムの結果と照合できます。

## C# SDKで検算する

「qadiff-accounting-tools」は、Coreを呼び出すC# SDK、CLI、簿記Web教材を提供します。C#では、元の帳簿を「AccountingInput」、照合する試算表と繰越残高を「AccountingResult」に入れます。

金額は最小通貨単位の整数を文字列で渡します。この例のJPYは小数桁数が0なので、「"30"」は30円です。仕訳と残高は借方を正、貸方を負で表します。当期の借方合計と貸方合計は、それぞれ0以上の金額で表します。 [SDKのデータ型](https://github.com/qadiff/qadiff-accounting-tools/blob/main/src/Qadiff.Accounting/Contracts.cs)

Windows、macOS、Linuxで、.NET 10 SDKと、Coreの「lean-toolchain」が指定するLeanを用意します。WindowsではLeanの公式手順に沿ってelanを入れ、PowerShellから「lake」を使えるようにします。 [Leanのインストール手順](https://lean-lang.org/install/manual/) · [.NET SDKのWindows向けインストール手順](https://learn.microsoft.com/ja-jp/dotnet/core/install/windows)

初めて試す場合は、GitHubから2つのリポジトリを同じディレクトリにクローンします。

```sh
git clone https://github.com/qadiff/qadiff-accounting-core.git
git clone https://github.com/qadiff/qadiff-accounting-tools.git
```

2つのリポジトリが並ぶ親ディレクトリから、使っているOSに対応する手順を実行します。

### macOS / Linux

```sh
(cd qadiff-accounting-core && lake build accounting-core)

qadiff_demo_dir="$(mktemp -d)"
qadiff_demo_dir="$(cd "$qadiff_demo_dir" && pwd -P)"
dotnet new console --name AccountingCheckDemo --framework net10.0 --output "$qadiff_demo_dir"
dotnet add "$qadiff_demo_dir/AccountingCheckDemo.csproj" reference \
  "$PWD/qadiff-accounting-tools/src/Qadiff.Accounting/Qadiff.Accounting.csproj"
```

### Windows（PowerShell）

この手順では、2つのリポジトリと同じ親ディレクトリにサンプルプロジェクトを作ります。

```powershell
Push-Location qadiff-accounting-core
try {
    lake build accounting-core
    if ($LASTEXITCODE -ne 0) { throw "Core build failed." }
} finally {
    Pop-Location
}

$qadiff_workspace = (Get-Location).Path
$qadiff_demo_dir = Join-Path $qadiff_workspace ("qadiff-check-" + [guid]::NewGuid().ToString("N"))
$qadiff_demo_project = Join-Path $qadiff_demo_dir "AccountingCheckDemo.csproj"
$qadiff_sdk_project = Join-Path $qadiff_workspace "qadiff-accounting-tools/src/Qadiff.Accounting/Qadiff.Accounting.csproj"
dotnet new console --name AccountingCheckDemo --framework net10.0 --output $qadiff_demo_dir
dotnet add $qadiff_demo_project reference $qadiff_sdk_project
```

### Program.csを書く

どのOSでも、前の手順で作った「$qadiff_demo_dir」内の「Program.cs」を次のコードで置き換えます。「input」には30円の仕訳を入れ、「candidate」には31円から集計した試算表と繰越残高を固定値で入れます。

```csharp
using System;
using System.Linq;
using Qadiff.Accounting;

var core = new AccountingCoreClient(args[0]);
const string yen = "JPY";

var input = new AccountingInput(
    Units: [new(yen, 0)],
    Opening: [new("cash", yen, "100"), new("capital", yen, "-100")],
    Entries: [
        new("sale-1", [new("cash", yen, "30"), new("sales", yen, "-30")])
    ]);

var candidate = new AccountingResult(
    Rows: [
        // 科目、通貨、期首、借方合計、貸方合計、期末
        new("cash",    yen,  "100", "31",  "0",  "131"),
        new("capital", yen, "-100",  "0",  "0", "-100"),
        new("sales",   yen,    "0",  "0", "31",  "-31")
    ],
    CarryForward: [
        new("cash", yen, "131"),
        new("capital", yen, "-100"),
        new("sales", yen, "-31")
    ]);

var reference = await core.CalculateAsync(input);
var cash = reference.Rows.Single(row => row.Account == "cash" && row.Unit == yen);
Console.WriteLine($"Reference cash closing = {cash.Closing}");

var verdict = await core.CheckAsync(input, candidate);
Console.WriteLine($"Valid = {verdict.Valid}");
foreach (var error in verdict.Errors)
    Console.WriteLine(error);
```

### 実行結果を確認する

プロジェクトを作成したターミナルで、Core実行ファイルのパスを引数に渡します。

**macOS / Linux**

```sh
dotnet run --project "$qadiff_demo_dir/AccountingCheckDemo.csproj" -- \
  "$PWD/qadiff-accounting-core/.lake/build/bin/accounting-core"
```

**Windows（PowerShell）**

Windowsでは実行ファイル名が「accounting-core.exe」になります。Coreのディレクトリから「lake env」で起動し、Leanのツールチェーンの環境を引き継ぎます。 [Lakeのコマンドリファレンス](https://lean-lang.org/doc/reference/latest/Build-Tools-and-Distribution/Lake/)

```powershell
$qadiff_core = (Resolve-Path "qadiff-accounting-core/.lake/build/bin/accounting-core.exe").Path
Push-Location qadiff-accounting-core
try {
    lake env dotnet run --project $qadiff_demo_project -- $qadiff_core
} finally {
    Pop-Location
}
```

実行結果は次のとおりです。

```text
Reference cash closing = 130
Valid = False
ROW_VALUE:cash:JPY
ROW_VALUE:sales:JPY
CARRY_FORWARD_MISMATCH
```

最初の行は「CalculateAsync」で求めた、元の帳簿の期末現金130円です。「CheckAsync」は元の帳簿と比較対象をJSONでCoreに渡し、Coreが再計算して照合します。検算は「CheckAsync」の1回で済みます。 [C# SDKガイド](https://github.com/qadiff/qadiff-accounting-tools/blob/main/apps/AccountingWeb/wwwroot/sdk.html) · [検算の実装](https://github.com/qadiff/qadiff-accounting-tools/blob/main/src/Qadiff.Accounting/AccountingCoreClient.cs)

- 「ROW_VALUE:cash:JPY」と「ROW_VALUE:sales:JPY」は、現金と売上の科目行に値のずれがあることを示します。
- 「CARRY_FORWARD_MISMATCH」は、繰越残高にもずれがあることを示します。この例では現金と売上の期末残高が候補の繰越残高にも反映されています。

## 簿記教材で仕訳と財務3表のつながりを読む

簿記Web教材では、Qadiff Accounting向けに作成した例題の仕訳を変えて、損益計算書（PL）、貸借対照表（BS）、キャッシュフローの集計（CS）を見比べられます。たとえば12万円の掛売上がある演習で、売掛金の回収額を9万円から6万円に変えると、期末現金は39万円から36万円に減り、売掛金は3万円から6万円に増えます。当期利益は12万円のままです。売上を計上する仕訳と、現金を回収する仕訳の役割を、金額を動かしながら追えます。 [掛売上と売掛金の回収](https://github.com/qadiff/qadiff-accounting-tools/blob/main/apps/AccountingWeb/guide.md#掛売上と売掛金の回収)

「qadiff-accounting-tools-test」は、PlaywrightでWebアプリと本物のLean実行ファイルを動かします。演習の試算表や財務3表を、別に書いたTypeScriptの整数計算や、テスト側に固定した期待値と照合します。画面に表示される利益や現金残高も確認します。 [ブラウザーテスト](https://github.com/qadiff/qadiff-accounting-tools-test/blob/main/specs/curriculum.spec.ts)

## 会計システムの移行と改修に使う

移行時には、移行元の期首残高と仕訳を保存し、移行先の試算表を取り出します。対象期間、科目ID、通貨と小数桁数をそろえて、移行先の試算表の各行を「Rows」、非ゼロの期末残高を「CarryForward」に入れます。この突合をテストに組み込むと、移行リハーサルや集計処理の改修ごとに「CheckAsync」で新しい出力を比較できます。

財務3表まで照合する場合は、勘定科目の区分と現金取引の活動区分を指定して「CheckStatementsAsync」を使います。 [財務3表の仕様](https://github.com/qadiff/qadiff-accounting-core/blob/main/docs/SPEC.md#8-linked-financial-statements)

Leanでは、検証済みの帳簿で通貨ごとの貸借が一致することと、照合が試算表の全行と繰越残高の一致を判定することを証明しています。検算が通れば、渡した帳簿と計算条件で結果が一致したと分かります。科目や税務処理の判断、帳簿の保存、承認、期間ロックは利用側が担います。 [Coreの保証範囲](https://github.com/qadiff/qadiff-accounting-core/blob/main/docs/guarantees.md) · [Toolsの仕様](https://github.com/qadiff/qadiff-accounting-tools/blob/main/docs/SPEC.md)

Qadiff Accountingは、Coreを手元でビルドしてSDKから呼び出せるプロトタイプです。

## 試してくださる方を募集しています

会計ソフトの開発や帳簿データの移行に関わっている方に、Qadiff Accountingを試していただけると嬉しいです。この記事のC#サンプルや、手元のテスト用の帳簿で、試算表の計算と検算を試せます。

試していただいたあと、うまくいったこと、手順で迷ったこと、ご自身のシステムで使うなら欲しい機能などを教えていただけると、さらに嬉しいです。ひとことでも、今後の改善の参考になります。[GitHub Issuesでフィードバックを送る](https://github.com/qadiff/qadiff-accounting-core/issues)
