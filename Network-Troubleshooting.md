Metastream servers are used to initiate peer-to-peer (P2P) connections. Servers are located at
- signal.rtc.getmetastream.com
- turn.rtc.getmetastream.com

## Supported browser

Metastream supports the following browsers:
- Chrome/Chromium
- Firefox
- Edge (new Chromium version)
- Opera
- Vivaldi
- Any Chrome-based browser with extension support

Make sure you're using one of the browsers above and that they're **using the latest version**.

## Browser extensions

Disabling browser extensions can help rule out conflicting issues. WebRTC is used to establish connections between peers which could be limited by extensions. This is common among privacy related extensions.

### Firefox

Check your config by entering `about:config` in the address bar. Search for `media.peerconnection.enabled` to see if it's disabled.

## Regional IP blocking

Certain regions may be blocked from accessing Metastream servers. This currently includes [Russia](https://isitblockedinrussia.com/?host=signal.rtc.getmetastream.com) due to government censorship.

If you're affected by this, you'll need a VPN in order to access Metastream servers for now.

## More help

For more general questions, [see the FAQ](https://github.com/samuelmaddock/metastream/wiki/FAQ).

If none of the above works for you, we might also be able to help out in the #support channel of the [Metastream Discord community](https://discord.gg/nfwPRb9).
