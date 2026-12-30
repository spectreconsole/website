---
title: Spectre.Console 0.58.0 released!
description: Recommended by 9 out of 10 doctors.
date: 2026-12-30
---

Version 0.58.0 of Spectre.Console has been released!

This release adds disabled choices in prompts, text prompts that can be cancelled, and table columns that share the available width. It also fixes many crashes and hangs in narrow consoles.

> [!CAUTION]
> There are breaking changes in this release. Please read the "Breaking Changes" section before upgrading.

## .NET 11

Spectre.Console now targets .NET 11, .NET 10, and .NET Standard 2.0. `WriteException` now works with NativeAOT, including the stack trace.

## Prompts

You can now disable choices in `SelectionPrompt` and `MultiSelectionPrompt`. A disabled choice is still shown, but it can't be selected:

```csharp
var prompt = new SelectionPrompt<string>().Title("Pick a spell");
prompt.AddChoice("Fireball").Disable();
prompt.AddChoice("Magic missile");

var spell = AnsiConsole.Prompt(prompt);
```

`TextPrompt` can now return a value when the user presses Escape, like the list prompts already could:

```csharp
var name = AnsiConsole.Prompt(
    new TextPrompt<string>("Name?")
        .AddCancelResult("nobody"));
```

Text prompts also support non-ASCII text, and Tab jumps to the next match when you search in a `SelectionPrompt`.

## Tables and Grids

Columns in tables and grids can have proportional widths. Here, the second column gets three times the width of the first one:

```csharp
AnsiConsole.Write(new Table()
    .Expand()
    .AddColumn(new TableColumn("Name").Width(new ProportionalWidth(1)))
    .AddColumn(new TableColumn("Description").Width(new ProportionalWidth(3)))
    .AddRow("Fireball", "Hurts a lot"));
```

Tables with cells that span columns now have the right width, and their borders connect properly.

## Progress and Live Displays

`ProgressTask.IncrementMaxValue` is a thread-safe way to add more work to a running task. When the console isn't interactive, indeterminate tasks are shown as "in progress" instead of a percentage.

Live displays no longer leave characters behind when something else is written to the console. `Task.Spinner()` no longer leaves a trail or throws a `TaskCanceledException` when the task completes.

## Console

* `AlternateScreenAsync` runs async code in the alternate screen.
* `AnsiConsoleSettings.In` lets you use your own input.
* `Profile.ResetSize` goes back to the actual console size after you've set a width or height.
* `Calendar.RemoveCalendarEvent` removes events from a calendar.
* `JsonText.NoWrap` keeps long strings on one line, so JSON is still valid when it's wider than the console.
* foot and WezTerm are now detected as terminals with ANSI support.

## ANSI Parser (Experimental)

Spectre.Console.Ansi now has a VT500 series parser, `AnsiParser`, that turns terminal output or input into tokens. The API might still change, so you need to suppress the `SPECTRE001` diagnostic to use it.

## Breaking Changes

**.NET 8 and .NET 9 are no longer targeted.** Apps on these versions still work, but they now use the .NET Standard 2.0 build. They also get two build warnings, because Microsoft.Bcl.AsyncInterfaces and Microsoft.Bcl.TimeProvider 11 don't support these versions. You can turn the warnings off by setting `SuppressTfmSupportBuildWarnings` to `true` in your project file.

**Spectre.Console.ImageSharp has moved** to [its own repository](https://github.com/spectreconsole/spectre.console.imagesharp) and is now released separately.

**Some text is now written as it is:**

* `AnsiConsole.Write(string)` no longer treats the text as a format string. If you doubled braces to work around this, `{{` is now written as `{{`.
* `MarkupInterpolated` and `MarkupLineInterpolated` now escape formatted values, such as a date with `[` in its format. Formatters that return markup on purpose are shown as plain text.
* `TextPrompt` now escapes choices and default values. A `Converter` that returns markup is shown as plain text.

**Progress:**

* `ProgressContext.IsFinished` is now `false` while there are tasks that haven't started. A `while (!ctx.IsFinished)` loop doesn't end until every task has been started and finished. Indeterminate tasks that haven't started are ignored.
* Setting `ProgressTask.MaxValue` to a negative number throws an `ArgumentOutOfRangeException`.

**Some widgets get a different size.** If you have snapshot tests, expect to update them:

* Trees only take the width they need, so a panel around a tree is no longer as wide as the console. Use `Expand()` to get the full width back.
* Panels are wide enough for their header.
* Tables with cells that span columns can be narrower.
* A `BreakdownChart` where all values are zero shows an empty bar.

**Spectre.Console.Testing:** `TestConsoleInput` no longer produces a character for navigation and function keys. The up arrow used to produce `&`, for example.

## What's Changed
* Fix infinite loop in TableMeasurer.CollapseWidths when wrappable columns have zero width (#2131) by @Juimun in https://github.com/spectreconsole/spectre.console/pull/2162
* fix(generator): filter out static or invalid spinners in SourceGenerator (#2061) by @HillkirkLautaro in https://github.com/spectreconsole/spectre.console/pull/2172
* add remove calendar event to CalendarExtensions by @AntekOlszewski in https://github.com/spectreconsole/spectre.console/pull/2169
* docs: add Turkish README translation by @ugur-murat-alt in https://github.com/spectreconsole/spectre.console/pull/2146
* Update dependencies by @patriksvensson in https://github.com/spectreconsole/spectre.console/pull/2176
* chore: Update dependency Microsoft.NET.Test.Sdk to 18.8.1 by @renovate[bot] in https://github.com/spectreconsole/spectre.console/pull/2148
* chore: Update dotnet monorepo to 5.6.0 by @renovate[bot] in https://github.com/spectreconsole/spectre.console/pull/2144
* chore: Update dependency verify.tool to v0.9.1 by @renovate[bot] in https://github.com/spectreconsole/spectre.console/pull/2195
* chore: Update dependency Polyfill to 11.2.0 by @renovate[bot] in https://github.com/spectreconsole/spectre.console/pull/2185
* chore: Update dependency Roslynator.Analyzers to v5 by @renovate[bot] in https://github.com/spectreconsole/spectre.console/pull/2192
* chore: Update dotnet monorepo by @renovate[bot] in https://github.com/spectreconsole/spectre.console/pull/2188
* chore: Update dependency Microsoft.NET.Test.Sdk to 18.9.0 by @renovate[bot] in https://github.com/spectreconsole/spectre.console/pull/2189
* chore: Update dependency xunit.runner.visualstudio to v4 by @renovate[bot] in https://github.com/spectreconsole/spectre.console/pull/2190
* chore: Update dependency MinVer to v8 by @renovate[bot] in https://github.com/spectreconsole/spectre.console/pull/2199
* chore: Update dotnet monorepo by @renovate[bot] in https://github.com/spectreconsole/spectre.console/pull/2200
* chore: Update dependency dotnet-sdk to v10.0.401 by @renovate[bot] in https://github.com/spectreconsole/spectre.console/pull/2201
* chore: Update dependency Microsoft.NET.Test.Sdk to 18.10.0 by @renovate[bot] in https://github.com/spectreconsole/spectre.console/pull/2202
* chore: Update dependency Polyfill to 11.3.0 by @renovate[bot] in https://github.com/spectreconsole/spectre.console/pull/2204
* Remove generic type from ListPromptRenderHook by @0xced in https://github.com/spectreconsole/spectre.console/pull/2205
* Add cycling through search results with tab by @AntekOlszewski in https://github.com/spectreconsole/spectre.console/pull/2139
* fix: Validate max value in ProgressTask to ensure it is zero or greater by @Rain6435 in https://github.com/spectreconsole/spectre.console/pull/2170
* Fix initial selection when no default value is set by @patriksvensson in https://github.com/spectreconsole/spectre.console/pull/2212
* Fall back to default console size when size is not positive by @patriksvensson in https://github.com/spectreconsole/spectre.console/pull/2211
* Use ordinal comparison when sorting generated emojis by @patriksvensson in https://github.com/spectreconsole/spectre.console/pull/2213
* Don't produce characters for navigation keys in TestConsoleInput by @patriksvensson in https://github.com/spectreconsole/spectre.console/pull/2214
* chore: Update dependency verify.tool to v0.9.2 by @renovate[bot] in https://github.com/spectreconsole/spectre.console/pull/2210
* chore: Update dependency Polyfill to 11.4.1 by @renovate[bot] in https://github.com/spectreconsole/spectre.console/pull/2209
* chore: Update dependency Microsoft.NET.Test.Sdk to 18.10.1 by @renovate[bot] in https://github.com/spectreconsole/spectre.console/pull/2207
* chore: Update dependency Roslynator.Analyzers to 5.0.1 by @renovate[bot] in https://github.com/spectreconsole/spectre.console/pull/2223
* chore: Update dependency SixLabors.ImageSharp to 3.2.0 by @renovate[bot] in https://github.com/spectreconsole/spectre.console/pull/2229
* Update to .NET 11 and move ImageSharp by @patriksvensson in https://github.com/spectreconsole/spectre.console/pull/2247
* test: add AnsiWriter unit tests by @MShahzad102 in https://github.com/spectreconsole/spectre.console/pull/2203
* fix: IsFinished should return false when a task has not started by @MateusMo in https://github.com/spectreconsole/spectre.console/pull/2183
* Support NativeAOT stack traces in WriteException by @slang25 in https://github.com/spectreconsole/spectre.console/pull/2208
* Fix hang when Overflow.Fold encounters a wide cluster narrower than the available width by @boxofyellow in https://github.com/spectreconsole/spectre.console/pull/2219
* Measure the panel header when the width is unconstrained by @lenamonj in https://github.com/spectreconsole/spectre.console/pull/2215
* Add Profile.ResetSize to restore automatic console dimensions by @Boulea7 in https://github.com/spectreconsole/spectre.console/pull/2231
* Escape markup in TextPrompt default value by @davide-pi in https://github.com/spectreconsole/spectre.console/pull/2234
* Adds fast path for cell width calculation of typical strings by @richardcocks in https://github.com/spectreconsole/spectre.console/pull/2238
* chore: Update dotnet monorepo to v11 by @renovate[bot] in https://github.com/spectreconsole/spectre.console/pull/2245
* chore: Update dependency xunit.runner.visualstudio to 4.0.1 by @renovate[bot] in https://github.com/spectreconsole/spectre.console/pull/2230
* chore: Update dependency Polyfill to 11.4.5 by @renovate[bot] in https://github.com/spectreconsole/spectre.console/pull/2224
* chore: Update dotnet monorepo to 5.12.0 by @renovate[bot] in https://github.com/spectreconsole/spectre.console/pull/2233
* chore: Update dependency verify.tool to v1 by @renovate[bot] in https://github.com/spectreconsole/spectre.console/pull/2248
* chore: Update dependency Microsoft.NET.Test.Sdk to 18.12.0 by @renovate[bot] in https://github.com/spectreconsole/spectre.console/pull/2232
* Indeterminate tasks show 'in progress' not percent by @bp-swdev in https://github.com/spectreconsole/spectre.console/pull/2243
* Add In property to AnsiConsoleSettings for custom input by @Samyra312007 in https://github.com/spectreconsole/spectre.console/pull/2218
* Skip legacy cursor operations when output is redirected by @Sudhakar7J in https://github.com/spectreconsole/spectre.console/pull/2252
* Fix: Broken [DebuggerDisplay] for Text by @MatsM16 in https://github.com/spectreconsole/spectre.console/pull/2222
* Detect foot and WezTerm as ANSI-capable terminals by @armadavalor in https://github.com/spectreconsole/spectre.console/pull/2241
* Restore cursor when a list prompt is cancelled by @HillkirkLautaro in https://github.com/spectreconsole/spectre.console/pull/2174
* Feature: AlternateScreenAsync by @MatsM16 in https://github.com/spectreconsole/spectre.console/pull/2220
* Erase whitespace-only input in TextPrompt when empty is not allowed by @Maneet7805 in https://github.com/spectreconsole/spectre.console/pull/2254
* Skip Console.ResetColor in the legacy backend when colors are disabled by @nurullahturkoglu in https://github.com/spectreconsole/spectre.console/pull/2255
* fix(breakdown-chart): do not render bar when all items have zero value by @lqkhanh295 in https://github.com/spectreconsole/spectre.console/pull/2256
* Add proportional column widths to tables and grids by @BobSilent in https://github.com/spectreconsole/spectre.console/pull/2237
* Fix hangs and exceptions when content gets a width of zero or less by @patriksvensson in https://github.com/spectreconsole/spectre.console/pull/2258
* Fix zero-width table columns and a NativeAOT crash on .NET 8/9 by @patriksvensson in https://github.com/spectreconsole/spectre.console/pull/2260
* Update System.Text.Json to 11.0.1 by @patriksvensson in https://github.com/spectreconsole/spectre.console/pull/2280
* fix(live): avoid holding renderer lock across console writes by @nphungthinh2601 in https://github.com/spectreconsole/spectre.console/pull/2282
* fix(progress): stop refresh thread even if it has not started by @joshbarros in https://github.com/spectreconsole/spectre.console/pull/2279
* fix(console): write literal string in AnsiConsole.Write(string) by @nphungthinh2601 in https://github.com/spectreconsole/spectre.console/pull/2281
* fix(progress): guard against non-positive speed in RemainingTime by @nphungthinh2601 in https://github.com/spectreconsole/spectre.console/pull/2283
* Fix leftover live-frame characters when MarkupLine wraps by @JohnyKid123 in https://github.com/spectreconsole/spectre.console/pull/2286
* Padder: clamp the width passed to the child to zero by @joji804 in https://github.com/spectreconsole/spectre.console/pull/2276
* Tree: report its content width when measured by @joji804 in https://github.com/spectreconsole/spectre.console/pull/2274
* Fix Task.Spinner() leaving a trail with wide or variable-width frames by @MateusMo in https://github.com/spectreconsole/spectre.console/pull/2262
* Fix TaskCanceledException when the spinner loop exits normally by @JohnyKid123 in https://github.com/spectreconsole/spectre.console/pull/2288
* Support CancelResult for TextPrompt by @red-stronghold in https://github.com/spectreconsole/spectre.console/pull/2253
* chore: Update dependency Roslynator.Analyzers to 5.1.0 by @renovate[bot] in https://github.com/spectreconsole/spectre.console/pull/2277
* chore: Update dependency Microsoft.NET.Test.Sdk to 18.13.0 by @renovate[bot] in https://github.com/spectreconsole/spectre.console/pull/2271
* chore: Update dependency xunit.runner.visualstudio to 4.0.2 by @renovate[bot] in https://github.com/spectreconsole/spectre.console/pull/2266
* Fix crashes when trees and padded tables do not fit by @patriksvensson in https://github.com/spectreconsole/spectre.console/pull/2289
* fix(TextPrompt): support non-ASCII characters in editable default values by @danjourno-dev in https://github.com/spectreconsole/spectre.console/pull/2159
* Use trusted publishing for NuGet packages by @patriksvensson in https://github.com/spectreconsole/spectre.console/pull/2291
* fix: add hint for markup link targets with spaces by @joji804 in https://github.com/spectreconsole/spectre.console/pull/2267
* chore: Update dependency Roslynator.Analyzers to 5.1.1 by @renovate[bot] in https://github.com/spectreconsole/spectre.console/pull/2295
* Stop Renovate from updating the compiler packages by @patriksvensson in https://github.com/spectreconsole/spectre.console/pull/2290
* fix(markup): escape interpolated IFormattable arguments by @Saad-elnagar in https://github.com/spectreconsole/spectre.console/pull/2285
* Fix multi-column TableCell width measurement and border intersections by @pratikcghag in https://github.com/spectreconsole/spectre.console/pull/2284
* chore: Update dotnet monorepo by @renovate[bot] in https://github.com/spectreconsole/spectre.console/pull/2270
* Add IncrementMaxValue method to ProgressTask (fixes #1893) by @Margalit111 in https://github.com/spectreconsole/spectre.console/pull/2196
* Add VT500 series parser by @patriksvensson in https://github.com/spectreconsole/spectre.console/pull/2057
* Support disabled items in selection prompts by @vurumalla92 in https://github.com/spectreconsole/spectre.console/pull/2265
* Add NoWrap to JsonText by @mivano in https://github.com/spectreconsole/spectre.console/pull/2298

## New Contributors
* @Juimun made their first contribution in https://github.com/spectreconsole/spectre.console/pull/2162
* @HillkirkLautaro made their first contribution in https://github.com/spectreconsole/spectre.console/pull/2172
* @ugur-murat-alt made their first contribution in https://github.com/spectreconsole/spectre.console/pull/2146
* @Rain6435 made their first contribution in https://github.com/spectreconsole/spectre.console/pull/2170
* @MShahzad102 made their first contribution in https://github.com/spectreconsole/spectre.console/pull/2203
* @MateusMo made their first contribution in https://github.com/spectreconsole/spectre.console/pull/2183
* @boxofyellow made their first contribution in https://github.com/spectreconsole/spectre.console/pull/2219
* @lenamonj made their first contribution in https://github.com/spectreconsole/spectre.console/pull/2215
* @Boulea7 made their first contribution in https://github.com/spectreconsole/spectre.console/pull/2231
* @richardcocks made their first contribution in https://github.com/spectreconsole/spectre.console/pull/2238
* @bp-swdev made their first contribution in https://github.com/spectreconsole/spectre.console/pull/2243
* @Samyra312007 made their first contribution in https://github.com/spectreconsole/spectre.console/pull/2218
* @Sudhakar7J made their first contribution in https://github.com/spectreconsole/spectre.console/pull/2252
* @MatsM16 made their first contribution in https://github.com/spectreconsole/spectre.console/pull/2222
* @armadavalor made their first contribution in https://github.com/spectreconsole/spectre.console/pull/2241
* @Maneet7805 made their first contribution in https://github.com/spectreconsole/spectre.console/pull/2254
* @nurullahturkoglu made their first contribution in https://github.com/spectreconsole/spectre.console/pull/2255
* @lqkhanh295 made their first contribution in https://github.com/spectreconsole/spectre.console/pull/2256
* @BobSilent made their first contribution in https://github.com/spectreconsole/spectre.console/pull/2237
* @nphungthinh2601 made their first contribution in https://github.com/spectreconsole/spectre.console/pull/2282
* @joshbarros made their first contribution in https://github.com/spectreconsole/spectre.console/pull/2279
* @JohnyKid123 made their first contribution in https://github.com/spectreconsole/spectre.console/pull/2286
* @joji804 made their first contribution in https://github.com/spectreconsole/spectre.console/pull/2276
* @danjourno-dev made their first contribution in https://github.com/spectreconsole/spectre.console/pull/2159
* @Saad-elnagar made their first contribution in https://github.com/spectreconsole/spectre.console/pull/2285
* @pratikcghag made their first contribution in https://github.com/spectreconsole/spectre.console/pull/2284
* @Margalit111 made their first contribution in https://github.com/spectreconsole/spectre.console/pull/2196
* @vurumalla92 made their first contribution in https://github.com/spectreconsole/spectre.console/pull/2265
* @mivano made their first contribution in https://github.com/spectreconsole/spectre.console/pull/2298

**Full Changelog**: https://github.com/spectreconsole/spectre.console/compare/0.57.2...0.58.0