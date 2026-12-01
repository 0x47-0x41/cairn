# Tasks

## 1. Progress bar

- [x] 1.1 `HTMLView`: read the scrolled fraction with `webViewOnScrollGeometryChange` (contentOffset / (contentSize − visible height)), nil when the content fits in the pane; do not use a script, the feed's JS stays disabled; check in Cairn Dev that a value follows the scrolling
- [x] 1.2 Display a 2-point accent-colored line, with no track, on the separator under the header (above the summary), the progress going up from `HTMLView` to `ArticleDetailView` through a binding, hidden for nil, without intercepting clicks nor being read by VoiceOver at each scroll; check in Cairn Dev: empty at the top, half, full at the bottom, absent on a short article, empty on reopening

## 2. Verification

- [x] 2.1 Spec scenarios in Cairn Dev, in light and dark, and with search (scrolling to the term advances the bar); `swift test` green and `BUILD SUCCEEDED`
