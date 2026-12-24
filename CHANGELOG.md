
## [1.49.4]

### Fixed

- Video components now load on devices whose clock is wrong. Previously, on a device running about a day ahead, the SDK requested access tokens over and over until the server rejected them with status code 429, and the components stayed blank. On a device running behind, they could stay blank after the app was launched again with an expired token.
- Video components can now load again after the SDK failed to get an access token, for example while the device was offline. Refreshing the component or opening a new one requests a token again. Previously, components kept failing until the app was launched again.
- When the server rejects an access token request with status code 429, the SDK now waits for about a minute before it tries once more. Components show their loading state during that time, so a failure is reported later than before.

## [1.49.3]

### Fixed

- With `StoryBlockConfiguration.autopause.isEnabled` set to `true`, tapping a story block video that paused at its end now plays it again from the start. Previously it stayed on its last frame.

## [1.49.2]

### Fixed

- In the V2 livestream player, giveaway cards no longer cover the chat input while the viewer types a message. Giveaway, trivia giveaway and comment giveaway cards, their draw results included, now move up above the chat input when the keyboard opens.
- The giveaway and trivia giveaway email cards now move up as a whole when their keyboard opens, so the submit button and the terms below the email field stay visible.

## [1.49.1]

### Fixed

- `livestreamLayoutImprovementEnabled` on `VideoPlayerContentConfiguration` and `StoryBlockConfiguration` now turns on the improved layout in the V2 livestream player. In 1.49.0, setting it to `true` had no effect and the player kept the current layout.

## [1.49.0]

### Added

- Added a Quality entry to the livestream player's more menu so viewers can pick a video rendition or go back to Auto. It shows for IVS and CDN livestreams while live, when the stream offers more than one rendition.
- Added `FireworkPlayerQualityControlling` and `FireworkPlayerQuality`. Players that adopt the protocol (the IVS support package, starting with its next release) get the Quality menu; players that don't keep working without it.
- Live shopping deals now update in real time when they are created, changed, or deleted during a stream.
- Added `livestreamLayoutImprovementEnabled` to `VideoPlayerContentConfiguration` and `StoryBlockConfiguration`. When it is `true`, the V2 livestream player shows the improved layout: a compact pinned message card, overlays kept to the bottom of the picture, swipe right to clear the screen, slimmer replay controls with a speed menu, and a watch mode when the phone is rotated. It defaults to `false`, which keeps the current layout.
- Added livestream offers to the V2 livestream player. An "Offers" button in the interaction row opens a sheet with the event's promotions, including codes viewers can copy, a countdown before an offer ends, and a "Learn more" link. Offers show only within their scheduled time, in live streams and in replays. Before a live stream starts, the button also shows on its trailer page when the V2 short video player is used.
- The V2 livestream player now shows a countdown when a viewer sends chat messages faster than the chat rate limit allows, and holds sending until the viewer can post again. Previously these messages were dropped without any feedback.
- Added `FireworkVideoSDK.openVideoPlayer(with:feedConfiguration:presentingViewController:isPictureInPictureEnabled:completion:)` and `FireworkVideoSDK.openVideoPlayer(source:playbackMode:feedConfiguration:isPictureInPictureEnabled:completion:)`. They open share links and content sources without a `VideoFeedViewController`, so they also work in SDK releases built without the video feed.
- Social attributions now show the Pinterest icon for videos imported from Pinterest.
- Added support for iPhone Duo.

### Changed

- Live shopping discounts now appear and expire automatically according to their configured start and end times across live streams, product detail views, and GraphQL feeds.
- Ads are always on and come only from FWAI interstitial and in-feed placements and from direct ads. Ad settings that use client side (CSAI) or server side (SSAI) insertion no longer show ads.
- Social attributions on imported videos now follow the channel's Social Attribution and Navigation Enabled settings. The author label is hidden when social attribution is off, and it opens the original post only when navigation is enabled. Attributions from sources that have no icon in the SDK are no longer shown.

### Removed

- Removed client side ad insertion through 3rd party ad SDKs (Google Ad Manager and Google IMA): `FireworkVideoSDK.nativeAdProvider`, `FireworkVideoSDK.interactiveMediaAdProvider`, `NativeAdProviding`, `NativeAdRepresentable`, `NativeAdRequest`, `NativeAdEventDelegate`, `InteractiveMediaAdProviding`, `InteractiveMediaAdSlotRepresentable` and `InteractiveMediaAdRequest`. The `FireworkGoogleIMA` and GAM supporting libraries are discontinued.

### Fixed

- A feed that waits for in-feed ads no longer waits for the whole ads fetch timeout when the ad request fails.
- Feed impressions are now reported for a feed whose view is placed directly in a window.
- The dynamic `FireworkVideo` framework no longer re-exports system classes such as `NSObject` and `AVPictureInPictureController`. Binaries linked against it bound those classes to `FireworkVideo` and crashed at launch with any `FireworkVideo` that doesn't re-export them.
- Opening a share link with `VideoFeedViewController.openVideoPlayer(with:...)` or `FireworkVideoSDK.openVideoPlayer(with:...)` now calls the completion once the first page loads: with success when it loads, and with the server's error when the link resolves to no content. Previously the completion reported success as soon as the player was shown, and the player then closed itself without reporting a failure.
- Long social attribution usernames in the short video player now end with an ellipsis instead of being cut off.
- Short videos keep playing while the viewer types an answer to a question. Previously focusing the answer or email field paused the video, and on long videos the skip controls covered the question.

## [1.48.5]

### Fixed

- Tapping the 10-second skip buttons several times in a row now moves the video by the full amount, and the progress bar and time label move with each tap. Previously, on a slow connection, a run of quick taps moved the video by only 10 seconds and the time label did not change.
- In livestream replays, skip buttons tapped before the video's duration has loaded are now ignored. Previously they jumped to the start of the replay.
- The play button no longer stays stuck on its loading spinner after the progress bar is dragged again before the previous seek finishes.

## [1.48.4]

### Fixed

- When `videoCompleteAction` is `.advanceToNext`, `feedCompleteAction` is `.loop`, and the player is muted, the first video now stays muted after the feed loops back from the last video. Previously it played with sound.

## [1.48.3]

### Added

- Added product viewing cues to the V2 livestream player. During a live stream, viewers see how many people are currently viewing a product, for example "12 people are viewing [Product]". Cues appear only when the feature is enabled for the event and are not shown in replays.

## [1.48.2]

### Changed

- CocoaPods trunk becomes read-only on December 2, 2026, so FireworkVideo and FireworkVideo-Static are now published to the [Firework specs repository](https://github.com/loopsocial/firework_ios_specs). To install this and later versions with CocoaPods, add `source 'https://github.com/loopsocial/firework_ios_specs.git'` and `source 'https://cdn.cocoapods.org/'` to the top of your Podfile. Keep the CDN source: other dependencies and earlier FireworkVideo versions are only available there.

## [1.48.1]

### Fixed

- When `videoCompleteAction` is `.advanceToNext` and `feedCompleteAction` is `.loop`, the first video now plays automatically after the feed loops back from the last video. Previously it stayed paused.

## [1.48.0]

### Added

- Added image overlays to the V2 livestream player, including animated images. Overlays stay synchronized with playback during live streams, replays, and restreams, including after seeking.
- Added comment giveaways to the V2 livestream player: viewers can see the keyword to post in chat, receive their own draw result, and open a reward link when they win.

### Changed

- Animated images now preserve individual frame timing, with support for GIF, APNG, and animated WebP on iOS 14 and later.
- Livestream replays now respect the replay interactions setting configured for the event. Disabling it hides recorded interactions while products and image overlays continue to replay; events without this setting retain the previous behavior.

### Fixed

- CDN livestreams, including recurring restreams, one-time restreams, and video-to-live events, now play their recording instead of showing a black screen and align with the broadcast when playback starts or resumes.
- Captions now display correctly on CDN livestreams.
- Live poll results now appear for all viewers when the host ends a poll, including viewers who did not vote. Ended polls no longer accept responses.

## [1.47.6]

### Fixed

- Live stream progress tracking pixels now follow how long the viewer has actually watched. Previously they followed the player's position in the stream, so a viewer who joined after the stream started sent every progress pixel up to that point as soon as playback began, and their `seconds_watched` was much higher than the actual time watched.

## [1.47.5]

### Fixed

- Live stream analytics now report how long the viewer has actually watched as `seconds_watched`. Previously the player's position in the stream was reported, which made live watch time much higher than the actual time watched, especially for viewers who joined after the stream started.

## [1.47.4]

### Fixed

- Tapping a product card in Player Deck now reports the `commerce:click_product_card` analytics event, including when the host app handles navigation through `fireworkShopping(_:didTapProductVariant:forVideo:)`.
- Tapping a sold out product card in Player Deck now also calls `fireworkShopping(_:didTapProductVariant:forVideo:)`, so the host app can handle it. If the host app does not handle it, no product detail is shown, as before.

## [1.47.3]

### Changed

- Renamed `PlayerDeckCardConfiguration.productListButton` to `productListToggleButton`, and `PlayerDeckProductListButtonConfiguration` to `PlayerDeckProductListToggleButtonConfiguration`, to match the Android SDK. The old names are removed.

## [1.47.2]

### Added

- Added `PlayerDeckItemContentConfiguration.cardConfiguration` and `borderColor` so hosts can theme the Player Deck bottom panel (product card, CTA, "Tap to watch", one-tap Add to Cart button, the expanded product list, and the product list expand / collapse button) for light and dark mode. Dynamic colors follow the system appearance automatically.

### Changed

- Updated the chevron icons of the Player Deck product list expand / collapse button.

## [1.47.1]

### Changed

- Hiding the video detail button (`videoDetailButton.isHidden`) now also hides the custom channel logo shown in its place in the short video and livestream players.

## [1.47.0]

### Added

- Added playback-speed and 10-second skip controls for livestream replays and longer videos.

### Changed

- Improved the "Remind Me" experience for livestream trailers, making it easier for viewers to add events to their calendar.
- Streamlined analytics reporting by removing redundant app lifecycle, session, and mute-state events.

## [1.46.3]

### Fixed

- Bug fix and improvements.

## [1.46.2]

### Fixed

- Product hydration requests now report each external product ID only once when multiple selected product units expand the same product, while hydration updates continue to apply to every unit-specific product entry.

## [1.46.1]

### Added

- Thumbnail play icons in Video Feed, Circle Story, and Player Deck can now be customized through `itemView.playIcon.display`, including the image, tint color for system-defined symbol images, and size.

### Changed

- The default thumbnail play icon now matches Web with a white play symbol on a gray circular backdrop, improving contrast and visual parity across Video Feed, Circle Story, and Player Deck.

### Deprecated

- `VideoFeedItemContentConfiguration.PlayIconConfiguration.iconWidth` in favor of `display.size`. When `display.size` is `nil`, the icon continues to use `iconWidth` for both its width and height.

### Fixed

- Live stream and video ad shopping analytics now report `_business_store_id` as the base62 encoded store id instead of the raw numeric id, so commerce events are no longer rejected by the pixel service. `Product.businessStore.id` now carries that encoded id for products delivered over REST or the live stream WebSocket; products from the GraphQL feed are unchanged.

## [1.46.0]

### Added

- Live shopping product cards now support `selected_product_unit_id`, allowing each card and its in-stream product detail view to represent a specific product unit.
- Product subtitles are now supported through `Product.productSubtitle` and `ProductCardDetails.productSubtitle` and are displayed on shopping product cards and in-stream product detail views.
- Player Deck product cards now support host-managed one-tap Add to Cart through `FireworkVideoShopping.playerDeckAddToCartDelegate` and `PlayerDeckItemContentConfiguration.addToCartButton`. The button is hidden by default; unhide it and assign the delegate before creating the Player Deck.

### Changed

- `useSafeAreaViewport` now defaults to `true` for all widgets, matching the Web player: autoplay visibility is measured against what is actually on screen — the screen minus the safe area, clipped by your own layout — instead of the widget's own bounds. Widgets scrolled off-screen now pause and resume on return, content under the status bar, a navigation bar or the home indicator no longer counts as visible, and a Story Block plays once at least half visible instead of at the first drawn pixel. Set `useSafeAreaViewport = false` to restore the previous behavior. Hosts using `managesAppearanceManually` are unaffected.
- The autoplay `triggerVisibilityPercentage` for Video Feed, Circle Story and Player Deck now defaults to `50` (previously `100`): the most visible item plays once at least half visible, instead of requiring a fully visible item. Set it back to `100` to restore the previous behavior.
- The autoplay viewport is now derived automatically from your view hierarchy, UIKit or SwiftUI: a widget scrolled out of your scroll container, covered by your own UI, or under a hidden or transparent ancestor reads as not visible — no host configuration needed.
- `PlayerDeckItemContentConfiguration.FirstDisplayMuteState` now spells its muted state `.muted` instead of `.default`. Behavior is unchanged.

### Deprecated

- `PlayerDeckItemContentConfiguration.FirstDisplayMuteState.default` in favor of `.muted`. It still resolves to the same muted state, so `onFirstDisplayMuteState = .default` keeps working with a deprecation warning. It is now a static property rather than an enum case, so it can no longer be used as a `switch` or `if case` pattern — match on `.muted` there.

### Fixed

- Autosizing is now fixed at construction: `autosizingEnabled` and the layout's kind are latched, and assigning a layout of the other kind to `FWSVideoFeedView` / `PlayerDeckView` is refused instead of half-applied. The SwiftUI wrappers latch on first render; give the view a new `.id()` to switch.
- Circle Story keeps its fixed height under autosizing and scrolls internally instead of expanding to its content.
- Autosized widgets no longer mis-report their height during scrolling, and autosized grids no longer scroll inside their own already-expanded height.
- Re-styling a layout instance in place — changing column count, spacing or insets on the object you already handed the SDK — now takes effect.
- An unmuted Player Deck no longer comes back muted after closing an in-app picture-in-picture window opened from its fullscreen player: the deck's mute state is captured when the unmuted PiP takes over the audio and restored when the PiP is dismissed. Changing the mute state via a card's mute button while the PiP floats still takes precedence.

## [1.45.2]

### Fixed

- Bug fix and improvements.

## [1.45.1]

### Fixed

- Widget wrapper views (`FWSVideoFeedView`, `FWSStoryBlockView`, `CircleStoryView`, `PlayerDeckView`) now detach and release their embedded view controller when an ancestor container view is removed from the hierarchy, preventing a memory leak in long-lived host view controllers.

## [1.45.0]

### Added

- Shopping V2 purchase tracking: a new `FireworkVideoSDK.trackPurchase(orderID:orderValue:currencyCode:countryCode:shippingPrice:subtotal:totalDiscounts:lineItems:_:)` overload with `Decimal` money amounts and a new `LineItem` type (`sku`, `price`, `quantity`, `productName`); purchased items are reported as `line_items` for GMV attribution parity with Web.
- Host-scroll-container and manual viewport support for Video Feed, Circle Story, Player Deck, and StoryBlock.

### Changed

- The `user:purchase` event reports the order value under `order_value` (previously `value`) and the purchased items under `line_items` (previously `product`), matching the Web integration.
- Purchase amounts are serialized in their shortest decimal representation (e.g. `5.28` instead of `5.2800000000000002`).
- In-app language overrides now also apply to LiveStream Kit content.
- Updated the Firework attribution displayed in the video detail player.

### Deprecated

- `FireworkVideoSDK.trackPurchase(orderID:value:currencyCode:countryCode:shippingPrice:subtotal:products:_:)` in favor of the new overload above. It still reports the Shopping V2 payload (`order_value` / `line_items`, with `PurchaseProduct.extProductID` sent as the line item `sku`).

### Fixed

- Autoplay now pauses and resumes correctly when embedded content leaves the viewport or is covered by another screen.
- StoryBlock controls remain responsive in SwiftUI scrolling containers.
- The V1 live-stream chat input remains visible above the keyboard.
- Live-stream replays no longer report invalid watch time.
- Player Deck control icons scale correctly.

## [1.44.9]

### Fixed

- Bug fix and improvements.

## [1.44.8]

### Fixed

- Bug fix and improvements.

## [1.44.7]

### Fixed

- Bug fix and improvements.

## [1.44.6]

### Fixed

- Bug fix and improvements.

## [1.44.5]

### Fixed

- Bug fix and improvements.

## [1.44.4]

### Fixed

- Bug fix and improvements.

## [1.44.3]

### Fixed

- Bug fix and improvements.

## [1.44.2]

### Fixed

- Bug fix and improvements.

## [1.44.1]

### Fixed

- Bug fix and improvements.

## [1.44.0]

### Added

- Support in-feed ads in StoryBlock and Player Deck.
- Add grid and single-column layouts for Player Deck.
- Add `VideoFetchConfiguration.maxVideos` to cap feed video loading.
- Add `useSafeAreaViewport` support for Player Deck autosizing.
- Add loading indicator support to the fullscreen video player.

### Fixed

- Bug fix and improvements.

## [1.43.12]

### Fixed

- Bug fix and improvements.

## [1.43.11]

### Fixed

- Bug fix and improvements.

## [1.43.10]

### Fixed

- Bug fix and improvements.

## [1.43.9]

### Fixed

- Bug fix and improvements.

## [1.43.8]

### Fixed

- Improved video feed scrolling performance: thumbnail images are now decoded and downsampled off the main thread.
- Reduced main-thread work when video feed cells are reused.

## [1.43.7]

### Fixed

- Bug fix and improvements.

## [1.43.6]

### Fixed

- Bug fix and improvements.

## [1.43.5]

### Fixed

- Bug fix and improvements.

## [1.43.4]

### Fixed

- Bug fix and improvements.

## [1.43.3]

### Fixed

- Bug fix and improvements.

## [1.43.2]

### Fixed

- Bug fix and improvements.

## [1.43.1]

### Fixed

- Bug fix and improvements.

## [1.43.0]

### Added

- Support chat during replay

### Changed

- Improvements and enhancements

### Fixed

- Bug fix and improvements.

## [1.42.13]

### Fixed

- Bug fix and improvements.

## [1.42.12]

### Fixed

- Bug fix and improvements.

## [1.42.11]

### Fixed

- Bug fix and improvements.

## [1.42.10]

### Fixed

- Bug fix and improvements.

## [1.42.9]

### Fixed

- Bug fix and improvements.

## [1.42.8]

### Changed

- Performance optimizations across several components.

### Fixed

- Address an issue where RUM was excessively attributing long tasks to the SDK.

## [1.42.7]

### Fixed

- Bug fix and improvements.

## [1.42.6]

### Fixed

- Bug fix and improvements.

## [1.42.5]

### Fixed

- Bug fix and improvements.

## [1.42.4]

### Fixed

- Bug fix and improvements.

## [1.42.3]

### Fixed

- Bug fix and improvements.

## [1.42.2]

### Fixed

- Bug fix and improvements.

## [1.42.1]

### Added

- Subtitle support for livestream, restream, and V2L events.
- AI disclaimer on AI-generated short videos and livestreams.
- Required terms & conditions acknowledgement for Question, Giveaway, and Trivia Giveaway in livestream.
- Terms & conditions link and required acknowledgement in short video, with a customizable click handler.

### Changed

- Locked livestream viewers no longer need to re-enter the access code after unlocking within the same session.

## [1.42.0]

### Added

- Support displaying prompts for AI generated content in the full-screen player.
- Support displaying the share entry in the player top.
- Support hiding arrow buttons for fullscreen player.
- Add feed complete action configuration.
- Support hiding products in hydration.

### Fixed

- Bug fix and improvements.

## [1.41.13]

### Fixed

- Bug fix and improvements.

## [1.41.12]

### Fixed

- Bug fix and improvements.

## [1.41.11]

### Changed

- Supports custom button size and custom shopping bag icon

## [1.41.10]

### Fixed

- Bug fix and improvements.

## [1.41.9]

### Fixed

- Bug fix and improvements.

## [1.41.8]

### Added

- Add `enterFullScreen` API for `FWSStoryBlockView` and `FWSStoryBlockSwiftUIHandler`.

## [1.41.7]

### Changed

- Handle thumbnail tap via cell gesture recognizer.

## [1.41.6]

### Changed

- Add support for shopping bag icon in video feed items
- Add Click callback to video feedview
- Add configuration to control video display mode when ratio mismatch with container

## [1.41.5]

### Fixed

- Bug fix and improvements.

## [1.41.4]

### Fixed

- Bug fix and improvements.

## [1.41.3]

### Changed

- Refined mute handling logic in Player Deck.
- Enhanced widget-level product hydration mechanism.

## [1.41.2]

### Added

- Support widget-level product hydration for player deck.
- Support checking SDK initialization status.

### Fixed

- Bug fix and improvements.

## [1.41.1]

### Fixed

- Bug fix and improvements.

## [1.41.0]

### Added

- Add option for fullscreen, share, and CC button on player deck
- Add social attribution to fullscreen player
- Support adding a CTA to a video which already has product(s) tagged

## [1.40.4]

### Fixed

- Bug fix and improvements.

## [1.40.3]

### Fixed

- Bug fix and improvements.

## [1.40.2]

### Fixed

- Bug fix and improvements.

## [1.40.1]

### Fixed

- Bug fix and improvements.

## [1.40.0]

### Added

- Player Deck support.
- Add channel videos content source.
- Viewport-based autoplay support.

## [1.39.10]

### Fixed

- Bug fix and improvements.

## [1.39.9]

### Fixed

- Bug fix and improvements.

## [1.39.8]

### Fixed

- Bug fix and improvements.

## [1.39.7]

### Fixed

- Bug fix and improvements.

## [1.39.6]

### Fixed

- Bug fix and improvements.

## [1.39.5]

### Added

- Support passing the app ID dynamically.

## [1.39.4]

### Fixed

- Bug fix and improvements.

## [1.39.3]

### Fixed

- Bug fix and improvements.

## [1.39.2]

### Fixed

- Bug fix and improvements.

## [1.39.1]

### Fixed

- Bug fix and improvements.

## [1.39.0]

### Added

- Apply seek bar to short videos/trailers when duration ≥ 300s.
- Support light theme for top interaction entries.

### Changed

- Activate the audio session only when necessary.

## [1.38.2]

### Added

- Support hiding product card for short videos and trailer.
- Support customizing loading indicator color.

### Fixed

- Bug fix and improvements.

## [1.38.1]

### Fixed

- Bug fix and improvements.

## [1.38.0]

### Added

- Support horizontal layout for livestream player.
- Support displaying terms and conditions link of question in livestream.

### Fixed

- Bug fix and improvements.

## [1.37.5]

### Added

- Support rendering GIF.

### Changed

- Remove the restriction that limits the SDK from reporting internal data only after obtaining ATT consent.

### Breaking Changes

- Remove `userID` from SDK initialization method.

## [1.37.4]

### Fixed

- Bug fix and improvements.

## [1.37.3]

### Fixed

- Bug fix and improvements.

## [1.37.2]

### Changed

- Show video feed poster based on image container aspect ratio.

### Fixed

- Bug fix and improvements.

## [1.37.1]

### Fixed

- Bug fix and improvements.

## [1.37.0]

### Added

- Support Dutch.
- Support vertical scroll player.
- Support closing fullscreen player immediately when Picture-in-Picture is enabled.
- Adapt Xcode 26.

### Changed

- Automatically play the livestream in the video feed, rather than the trailer, when the livestream status is active.
- Automatically play the replay in the video feed, rather than the trailer, when the livestream status is replay.
- Hide the arrow buttons when they are obscured by the replay interactive controls.

## [1.36.2]

### Fixed

- Bug fix and improvements.

## [1.36.1]

### Fixed

- Bug fix and improvements.

## [1.36.0]

### Added

- Support modern (v2) design for short videos.
- Support Traditional Chinese.

## [1.35.2]

### Added

- Support customizing in-app PiP position.

## [1.35.1]

### Added

- Add additionalControlsInset for embedded story block.
- Add shouldExtendMediaOutsideSafeArea for fullscreen player.
- Support configuring status bar style and visibility for fullscreen player.

## [1.35.0]

### Added

- Adapt re-stream.
- Add callback for clicking story block to fullscreen.

### Fixed

- Bug fix and improvements.

## [1.34.1]

### Fixed

- Bug fix and improvements.

## [1.34.0]

### Added

- Support multiple winners for Giveaway and Trivia Giveaway.
- AI Copilot support.
- Enable Chat Font Color Customization for general messages.

### Fixed

- Bug fix and improvements.

## [1.33.3]

### Fixed

- Bug fixes and improvements.

## CHANGELOG

## [1.33.2]

### Added

- Support coupon code.

## [1.33.1]

### Changed

- To maintain consistency with Android, set the initial product list height to 80% of the player height on iOS.

## [1.33.0]

### Added

- Support Romanian
- Support Trivia Giveaway

## [1.32.0]

### Added

- Support Swedish.
- Support Indonesian.
- Show carousel slider below pinned products on livestream.
- Add custom callback for clicking Giveaway Terms & Conditions.

### Changed

- Optimize Hungarian translations.

## [1.31.0]

### Added

- Global audio state setting
- Add configuration to hide "Tap to enter livestream"

### Changed

- Enhance the product list page
- Place the most recently pinned product at the forefront

## [1.30.0]

### Added

- Support French.
- Support Portuguese.

### Changed

- Handle iOS and Android modern player differences.

## [1.29.9]

### Fixed

- Bug fixes and improvements.

## [1.29.8]

### Fixed

- Bug fixes and improvements.

## [1.29.7]

### Fixed

- Bug fixes and improvements.

## [1.29.6]

### Fixed

- Bug fixes and improvements.

## [1.29.4]

### Fixed

- Bug fixes and improvements.

## [1.29.3]

### Fixed

- Bug fixes and improvements.

## [1.29.2]

### Fixed

- Bug fixes and improvements.

## [1.29.1]

### Added

- Add like count widget in modern(v2) livestream player.
- Support customizing livestream username.
- Support hiding livestream username.
- Add completion callback for startFloating and dismiss full-screen player.
- Support opening video player using content source.
- Support product impression analytics callbacks.
- Support showing range price and discount for product list page.
- Support small size story block for livestream.

### Changed

- Change the product list to a light theme on modern(v2) livestream player to ensure consistency with Android.
- Replace the bag icon with "Shop" text on the product list to align with Android.

### Fixed

- The feature to hide product prices is not functioning correctly.
- The product sold-out state is inaccurately displayed under certain conditions.
- Player logo configuration doesn't work.

## [1.29.0]

### Added

- Support hiding products in livestream.
- Support multi-pin for poll, question and giveaway.

### Fixed

- Bug fixes and improvements.

## [1.28.3]

### Fixed

- Bug fixes and improvements.

## [1.28.2]

### Fixed

- Bug fixes and improvements.

## [1.28.1]

### Added

- Support Apple native PiP for short videos.

## [1.28.0]

### Added

- Display countdown timer based on business portal configuration.
- Support private messages for replay.
- Add `FireworkVideoSDK.externalAdTrackingEnabled` to support disabling VAST tracking to external ad servers.
- Support link interaction in livestream.
- Hide interactions before users enter active livestream.

## [1.27.7]

### Fixed

- Bug fixes and improvements.

## [1.27.6]

### Added

- Add `getHostAppNavigationController` API.

## [1.27.5]

### Fixed

- Bug fixes and improvements.

## [1.27.4]

### Fixed

- Bug fixes and improvements.

## [1.27.3]

### Changed

- Disable bitcode.

## [1.27.2]

### Fixed

- Optimize codes.

## [1.27.1]

### Changed

- Adjust ADA focus order.

## [1.27.0]

### Added

- Support horizontal short videos.
- Add `horizontalLayout` property in `VideoPlayerContentConfiguration`.

## [1.26.4]

### Fixed

- Bug fixes and improvements.

## [1.26.3]

### Fixed

- Fix ADA issue.

## [1.26.2]

### Fixed

- Fix Voiceover focus issue.

## [1.26.1]

### Fixed

- Fix new livestream player bug.

## [1.26.0]

### Added

- New livestream player design.
- Add `FireworkVideoSDK.livestreamPlayerDesignVersion` API for switching livestream designs.

## [1.25.2]

### Added

- Display placeholder when no option is selected.

### Fixed

- Story block does not display video under certain conditions.

## [1.25.1]

### Added

- Add `showDrawerEmbeddingViewController` method in `FireworkVideoSDK`.
- Add `isHiddenForNoAvailableVariant` property in `ProductCardConfiguration`.
- Add `isNoVariantSelectedByDefault` property in `ProductDetailsContentConfiguration`.
- Add `isTitleHiddenWhenAutoplay` property in `AutoplayConfiguration`.
- Add `isOriginalPriceHidden` property in `PriceConfiguration`.
- Add `isOriginalPriceHiddenForNoSelectedVariant` property in `ProductDetailsContentConfiguration`.
- Add `imageUrls` method in `ProductVariantBuilder`.

## [1.25.0]

### Added

- Support Turkish.
- Support customizing the share url.

## [1.24.9]

### Fixed

- The product description for video ad is empty.

## [1.24.8]

### Fixed

- Story block does not display normally under certain conditions.

## [1.24.7]

### Added

- Add video mute event callback(`fireworkVideoDidMute`) delegate method.
- Add video unmute event callback(`fireworkVideoDidUnmute`) delegate method.
- Add video close event callback(`fireworkVideoDidClose`) delegate method.
- Add video auto pause callback(`fireworkVideoDidAutomaticallyPause`) delegate method.
- Add video auto resume callback(`fireworkVideoDidAutomaticallyResume`) delegate method.

### Changed

- Trigger video resume event callback(`fireworkVideoDidResume`) only when users play the video manually.
- Trigger video complete event callback(`fireworkVideoDidFinishPlaying` and `fireworkVideoDidFinishPlayingAd`) only when the video plays to end.

## [1.24.6]

### Added

- Add `product` and `variant` properties in `SelectedProductVariant` struct.

## [1.24.5]

### Added

- Add `isAutoplay` field in `VideoPlaybackDetails` struct.
- Support swapping the position of the volume/mute button and cc/subtitle icon on the short video player.
- Support configuring the background color and text color for cc/subtitle.
- Add `dismissFullScreenPlayer` API.

### Changed

- Trigger video playback event callbacks for autoplay in the video feed item in the carousel/grid.
- Screen reader update (short video).

## [1.24.4]

### Added

- Support Hungary language.

### Fixed

- Shopping hydration API does not replace the product card image.

## [1.24.3]

### Added

- Expose the entire product object for shopping hydration API.

## [1.24.2]

### Added

- Support hiding player ellipses button.
- Support customizing unavailable text.

### Fixed

- Cart icon doesn't render properly.

## [1.24.1]

### Added

- Support merging and replacing product variants dynamically.

### Fixed

- Some `UIViewController` APIs don't work for `PlayerViewController`.

## [1.24.0]

### Added

- Add video ads content source.
- Support autoplay setting for story block.
- Support the full screen setting for story block.
- Support hiding player ad badge.
- Support hiding player caption.

## [1.23.2]

### Fixed

- [RN] [iOS] There is an unexpected top margin on story block when embedding story block in FlatList/ScrollView.

## [1.23.1]

### Fixed

- Touchscreen is not working when video is playing in PIP mode on iPad.
- Keep product impression/click event reporting consistent with Web.

## [1.23.0]

### Added

- Support live commerce UI/UX customization.
- Make the copies for main entries consistent with Android.
- Display forward and backward arrows for the full-screen player.
- Hide or show the chat message when it's deleted or undeleted in business portal
- Hide the product icon when the product list is empty

## [1.22.0]

### Added

- Analytics Logger API for tracking user actions on the video player which can be accessed `FireworkVideoSDK.analytics.logger'.
- Ability to specify first display beahvior for StoryBlockViewController using `StoryBlockConfiguration.onFirstDisplay` property.

## [1.21.0]

### Added

- `feedID` to the `FeedEventDetails` type.
- `VideoDetails` to the handleCustomCTAClick delegate method.
- Data Track Level API, `FireworkVideoSDK.dataTrackingLevel` to define the level of data tracking for the SDK. The default value is `.all`.
- Added the ability to override the product click action on LiveStream and Replay using the `FireworkVideoShoppingDelegate` API.

```swift
func fireworkShopping(_ fireworkShopping: FireworkVideoShopping, didTapProductVariant item: SelectedProductVariant, forVideo video: VideoDetails) -> Bool
```

### Deprecated

- `fireworkShopping(_:didTapLinkButtonAt:withURL:)` has been deprecated in favor of `fireworkShopping(_:didTapLinkButtonAt:fromVideo:withURL:)`.
- `handleCustomCTAClick(_:url:)` has been deprecated in favor of `handleCustomCTAClick(_:url:for:)`.

## [1.20.1]

### Fixed

- Certain CTA text was not properly updating under certain conditions.

## [1.20.0]

### Added

- Added privacy manifest configuration to ensure compliance with privacy guidelines and regulations. Clients must use the `AppTrackingTransparency` framework to present an app-tracking authorization request to the user and provide the tracking authorization status.

### Changed

- `FireworkVideoSDK.initializeSDK()` must be called after the app is launched and before utilizing any Firework components. Failing to do so will result in an app crash, ensuring the smooth execution of development tasks.

## [1.19.0]

### Added

- The `isEnabled` property has been introduced to the `VideoPlayerLogoConfiguration` class, providing the flexibility to enable or disable touch event on the logo button, thereby controlling the functionality to open the details page.
- The `shadow: ViewContentConfiguration.ShadowConfiguration` property has beem introduced to the `VideoFeedItemContentConfiguration` class, providing the flexibility to customize the feed item shadow's opacity, color, and offset.

## [1.18.0]

### Changed

- `VideoFeedViewControllerDelegate.videoFeed(_:didFailToLoadFeed:)` will now be invoked with the following error; `VideoFeedError.contentSourceError(.emptyFeed)`. This error occurs when the initial feed load contains no content and the request was successful.
- `StoryBlockViewControllerDelegate.storyBlock(_:didFailToLoadFeed:)` will now be invoked with the following error; `StoryBlockError.contentSourceError(.emptyFeed)`. This error occurs when the initial feed load contains no content and the request was successful.

### Added

- `VideoPlayerContentConfiguration`, `VideoFeedContentConfiguration`, and `StoryBlockConfiguration` now contain a new property `replayBadge: ReplayBadgeConfiguration` to toggle the replay badge visibility. Default is hidden.
- add `CountdownTimerConfiguration` in `VideoPlayerContentConfiguration` and `StoryBlockConfiguration`. It can display a countdown timer add a remind me flow so that our customers can add to their calendars when to go live. Default is hidden.

## [1.16.0]

### Changed

- `PlayerViewController` method `pause()` can now be called before the video playback begins
- The `PlayerViewController` is now a wrapper of the underlying player designed to avoid retain cycles that may be caused by integrating with one of the many SDK delegates. This new view controller has very limited functionality (see CTA handler header docs for more details)

### Fixed

- Optimized thumbnail image fetching

## [1.15.0]

### Added

- Product price labels show/hide state controlled by GraphQL Product.hidePrice boolean value
- Added configuration for Product Card UI, including size, background color, rounded corners, etc.
- Introducing a new property, `logoConfiguration`, in the `VideoPlayerContentConfiguration` that enables users to define the option to be used for displaying the logo instead of the ellipsis.
  `public var logoConfiguration = VideoPlayerLogoConfiguration()`

### Deprecated

- PriceConfiguration 'isHidden' local configuration field

## [1.14.0]

### Changed

- `VideoFeedViewController` underlying `UICollectionView` is now dynamically constrained to `safeAreaLayoutGuide` based the type of `VideoFeedLayout` used. `VideoFeedHorizontalLayout` will not constrain to `safeAreaLayoutGuide` whereas `VideoFeedGidLayout` will.
- Centered video detail options

## [1.13.0]

### Added

- Ability to customize product card by changing the corner radius, hiding price labels, and hiding CTA button.

### Changed

- Dropped support for iOS 12.0 and below.

## [1.12.0]

### Added

- New product card provided in short video
- New content source for single video or livestream for Video Feed and Storyblock:
  `VideoFeedContentSource.singleContent(videoOrLiveStreamID: EncodedID)`
  `StoryBlockContentSource.singleContent(videoOrLiveStreamID: EncodedID)`
- New API to configure `StoryBlockViewController`:
  `public var viewConfiguration: StoryBlockConfiguration { get set }`
- Introducing a new property, `titleConfiguration`, in the `VideoDetailContentConfiguration` that enables users to define the visibility of the video title on the detail section page.
  `public var titleConfiguration = VideoDetailTitleConfiguration()`
- New product detail page
- Ability to define custom navigation handling when user taps on product card.
- Ability to customize the images of the full screen player buttons namely: video detail button, mute/unmute button, close button, play/pause button.

## [1.11.0]

### Added

- Support Poll in short videos
- Support Questions in short videos
- Support SKU playlist. Add `skuPlaylist` in `VideoFeedContentSource`

### Fixed

- Mute Button Parity Issues
- Number on the Un-read chat messages in live stream doesn't display properly
- User is not able to edit username on the live stream videos

## [1.10.0]

### Added

- `FireworkLowLatencyStreaming` SPM support
- `FireworkGoogleIMA` SPM support
- `FireworkGoogleAdManager` SPM support (Supports Google Ad Manager integrations)

- New `width` property on `VideoPlayerCTAConfiguration` that allows users to adjust the size of the CTA button. This property is defined as a public enumeration VideoPlayerCTAWidth, which has three possible cases:

`fullWidth`: This case allows users to set the button width to be the full width of the view, with leading and trailing values of 16.
`compact`: This case sets the button width to be 50% of the view width, with leading and trailing values of 16. The button content size will always take priority over the percentage width.
`sizeToFit`: This case sets the width of the button to fit the size of the button text, while respecting the leading and trailing values of 16.

- VAST tracking for non-autoplayed ads in feed thumbnails.
- support 'Select Replay' feature which allows us to choose from which moment users will see the video being played when opening the live stream.

- Introducing a new `cartAction` property in the `FireworkVideoShopping` that enables users to define their own custom action when the shopping cart is selected.

## [1.9.0]

### Added

- `start()` and `stop()` APIs on `PictureInPictureController` to start and stop any eligible player without feedID parameter
- VAST tracking for autoplayed ads in feed thumbnails
- Hashtag content source

### Changed

- Live stream UI improvements
- Swift Package includes supporting libraries
- CocoaPod includes supporting libraries

### Fixed

- Player RTL issues
- Player rotation issues

## [1.8.0]

### Added

- Added `didTapLinkButtonAt` function for `FireworkVideoShoppingDelegate` in order to allow a custom action when link button in the product description is tapped.
- Updated CTA Button for generic use, allowing customize text to "Add to cart" or "Shop now".
- Updated `addProductVariantToCart` function to `productVariantCTASelected` on `FireworkVideoShoppingDelegate` and added `.none` option for the completion handler.

## [1.7.0]

### Added

- APIs to programmatically place video player to floating mode within the application.
- Updates Firework Branding
- Adds configuration for hiding link within the product description
- Improves player accessibilty

## [1.6.0]

### Added

- Improved Picture in Picture API

## [1.5.0]

### Added

- Floating player fuctionality. This feature complements Picture in Picture by supporting a custom floating player that can be used within the application. Apple's Picture in Picture will automatically be used when the user switches to another app while watching a live stream.
- Improved Firework share link handling

### Fixed

- Story block automatically pauses when no longer on screen
- Overlap of pinned products and interactions while in live stream

## [1.3.0]

### Added

- Multiple product pinning

### Fixed

- Crash on iOS 16 when returning to the app from Apple Native PiP

## [1.2.0]

### Added

- Picture In Picture functionality
- `PictureInPictureController` can be used for livestreams
- Subtitle support for short videos (.vtt files)

## [1.1.0]

### Added

- Purchase sale tracking API
- `DrawerControllerRepresentable` for story block to dismiss drawer
- Custom VAST attributes support
- In feed ad support

## [1.0.0]

### Added

- Story block playback API
- Story block UI improvements and optimizations
- Accessibility improvements
- Localization for all components

### Changed

- Live Stream Provider APIs have been updated

## Breaking Changes

The Live Stream Provider APIs have changed which means you must also pull in the latest version of the supporting libraries.
For more details please follow the instructions on the corresponding supporting lib repo.

### Fixed

- Live Stream Chat Emoji delay
- Image correct for RTL languages

## [0.18.0]

### Added

- Story block UI component
- RTL support
- Arabic translations

### Changed

- Product unit option names are now used when hydration occurs
- Fix for video event callback

## [0.17.0]

### Added

- Configurable CTA display delay

## Breaking Changes

Direct references can be quickly updated by adding `contentConfiguration` after the `ctaButton` property.

```swift
var config = VideoPlayerContentConfiguration()

// From
config.ctaButton.backgroundColor = .green
config.ctaButton.textColor = .black
config.ctaButton.font = .systemFont(ofSize: 12)

// To

config.ctaButton.contentConfiguration.backgroundColor = .green
config.ctaButton.contentConfiguration.textColor = .black
config.ctaButton.contentConfiguration.font = .systemFont(ofSize: 12)
```

Type creation has changed as well and will require updating your instantiation routine. Continue creating the `ButtonContentConfiguration`, but instead of assigning it to the `VideoPlayerContentConfiguration.ctaButton` you will need to create a new type `VideoPlayerCTAConfiguration`. Then assign your existing `ButtonContentConfiguration` value to the property `contentConfiguration` on the `VideoPlayerCTAConfiguration` type. Finally, assign the value of the `VideoPlayerCTAConfiguration` to the `VideoPlayerContentConfiguration.ctaButton` property.

```swift
var config = VideoPlayerContentConfiguration()

let existingCTAConfig = ButtonContentConfiguration()
//config.ctaButton = existingCTAConfig // Won't compile

// Remove the old assignment and replace with this new configuration
var ctaConfig = VideoPlayerCTAConfiguration()
// Simply reassign to contentConfiguration on the VideoPlayerCTAConfiguration type
ctaConfig.contentConfiguration = existingCTAConfig
config.ctaButton = ctaConfig
```

## [0.16.0]

### Added

- Dynamic Content content source
- Autoplay video in thumbnails
- Support for external live stream player

### Changed

## Breaking Changes

- Replace the VideoPlayerContentConfiguration parameter of the func VideoFeedViewController.openVideoPlayer with type VideoFeedContentConfiguration

## [0.15.0]

### Added

- Support for live stream playback
- Live stream callback events

## [0.14.1]

### Changed

- Fixes an issue where the CTA button may not appear in certain conditions

## [0.14.0]

### Added

- Configurable Ad badge

### Changed

- Fixes an issue where the CTA text color configuration would not be updated
- Fixes an issue where the shopping callback to update the shopping cart icon would not be called in certain scenarios

## [0.13.0]

### Added

- Playlist group content source
- Configurable playback button on video player
- Configurable mute button on video player
- Configurable sponsored label on thumbnail feed
- Xcode documentation archive

### Changed

## Breaking Changes

- `FireworkVideoFeedDelegate.fireworkVideoDidTapVideoThumbnail(_:)` is now `FireworkVideoFeedDelegate.fireworkVideoDidTapThumbnail(_:)`
- `FeedEventDetails.videoID` is now `FeedEventDetails.id`. This property can represent either a video or a playlist id. You can use the `FeedEventDetails.source` to determine if id represents a video or playlist.

### Removed

- Removes support for iOS 11

## [0.12.0]

### Added

- Adds support for videos with products
- Adds shopping cart and product hydration integration
- Adds CTA button configuration
- Adds client side ability to customize CTA button action handling

## [0.11.0]

### Added

- Adds client side ad insertion logic for GAM integration.

## [0.10.0]

### Added

- Ability to force refresh video feeds.
- Ability to pass VideoPlayerContentConfiguration when opening a video player with share link.

## [0.9.1]

### Changed

- Fixes an issue where the custom share link would not be properly updated.

## [0.9.0]

### Changed

- Optimized ad insertion for more accuarate interstitial ad placement.

## [0.8.0]

### Added

- Support for Google IMA Ads SDK.

### Changed

- Video Player UI v2

## [0.7.0]

### Added

- Server configuration switch to stop duplicate Direct ads from being shown in the feed in the same session.

## [0.6.0]

### Added

- Open video player with share link or encoded `fwplayer` parameter.
- Add localization support for Japanese, Polish, Portuguese (Brazil), Russian, and Spanish.

## [0.5.0]

### Added

- Configurable sharing functionality in video player.
- Playback delegate event for share button tap.
- Feed delegate for video thumbnail tap.

### Changed

- Renamed `VideoPlayerContentConfiguration.FadeOutDelay.none` to `VideoPlayerContentConfiguration.FadeOutDelay.disabled` to remove ambiguity.
- Better support for launching the video player from landscape orientation.

## [0.4.0]

### Added

- Video player tool tip user onboarding aides.
- Video player tool tip can now be disabled.
- When using a channel source, the video feed can be initialized with a playlist encoded ID.

## [0.3.0]

### Added

- Support for Google AdMob Native Ads.
- Video player can now be set to fit a specific size or to full bleed.

### Changed

- iOS versions 11 through iOS 14.4 now supported.
- The channel video sources now uses channel encoded ID instead of the channel name.

### Removed

- Publisher ID is no longer required or supported by the SDK.

## [0.2.0]

### Added

- `initializeSDK` can now be called with an optional userID parameter that can be used to link SDK metrics against a specific identity.
- Video feed can now be configured with a Channel source that displays videos from a given Channel ID.

### Changed

- Client ID is now replaced by App ID.
- A Publisher ID is also required to use the SDK.
- `FireworkVideoPlaybackDelegate` exposes additional delegate methods for video playback.

## [0.1.0]

### Added

- Initial Release with Sample Code
