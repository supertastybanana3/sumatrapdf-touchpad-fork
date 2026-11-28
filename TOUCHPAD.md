# SumatraPDF with smooth touchpad scrolling

This is a fork of [SumatraPDF](https://github.com/sumatrapdfreader/sumatrapdf) 3.6.1 that makes scrolling and zooming with a Windows Precision Touchpad feel like it does in a web browser.

It is not affiliated with the SumatraPDF project.

## What is different

- **Two-finger scrolling follows your fingers 1:1.** Stock SumatraPDF receives the touchpad as mouse-wheel messages and scrolls in 16px line steps.
- **Flick to scroll with inertia.** Lift your fingers mid-swipe and the document keeps gliding and slows down.
- **Pinch to zoom follows your fingers.** While pinching, the pages that are already rendered are only stretched; they are re-rendered once when you lift your fingers. This avoids the shimmer caused by sharp and stretched frames alternating.
- **Stretched pages look right while waiting for a re-render.** They are scaled with `HALFTONE` instead of the default `BLACKONWHITE`, which made text look bold for a moment after zooming out and gave jagged edges when zooming in.
- **Two pages are prerendered ahead and behind** (instead of one) in continuous layouts, so fast flings run into fewer blank pages.

This applies to the continuous layouts. Single page, facing and book view, and presentation mode keep the original behavior (the touchpad flips pages there). Mouse wheel and touchscreen input are unchanged.

## How it works

Touchpad contacts are handed to [DirectManipulation](https://learn.microsoft.com/en-us/windows/win32/directmanipulation/direct-manipulation-portal): on `DM_POINTERHITTEST`, a `PT_TOUCHPAD` pointer is given to a viewport with `DIRECTMANIPULATION_VIEWPORT_OPTIONS_MANUALUPDATE`, the viewport is updated once per vertical blank while a manipulation runs, and the changes of the content transform are applied as scroll offsets (or as zoom while pinching). This is the same approach Chromium uses in its `DirectManipulationHelper`.

The code is in `src/Canvas.cpp` (search for `DirectManipulation`), with small changes in `src/DisplayModel.cpp` (prerendering), `src/RenderCache.cpp` (stretch mode) and `src/SumatraPDF.cpp` (attaching to the canvas window).

`SumatraPDF.exe -bench <file> <pages>` renders at zoom 1.0 by default; set the environment variable `SUMATRA_BENCH_ZOOM` to benchmark another zoom.

## Building

With Visual Studio 2022:

```
msbuild vs2022\SumatraPDF.sln /t:SumatraPDF /p:Configuration=Release /p:Platform=x64 /m
```

The result is `out\rel64\SumatraPDF.exe`. Only the 64-bit Release build has been tested, on Windows 11 with a Precision Touchpad.

## License

The same as SumatraPDF: GPLv3 ([COPYING](COPYING)), with some code under BSD ([COPYING.BSD](COPYING.BSD)).

---

## 日本語

SumatraPDF 3.6.1 を改造して、Windows の高精度タッチパッドでのスクロールと拡大縮小を、ブラウザと同じような感触にしたものです。SumatraPDF 本家とは関係ありません。

- 2本指のスクロールが指に1:1で付いてくる（本家は16pxずつ進む）
- 払うと惰性で流れて、だんだん止まる
- ピンチで拡大縮小。指を離したあとに1回だけ描き直すので、ちらつかない
- 描き直しを待つ間の仮の表示で、文字が太ったりギザギザしたりしない
- 連続表示では前後2ページを先に描いておく

連続表示のときだけ効きます。マウスホイールとタッチスクリーンの動きは本家と同じです。ビルド方法は上の「Building」を見てください。
