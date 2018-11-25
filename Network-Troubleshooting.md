If you're having trouble connecting to a friend in Metastream, it's important to know which method you're using to connect. There are three possible methods: Discord, Friend Codes, and Direct IP.

## [Discord](https://discordapp.com/)

Discord invites for Metastream rely on Friend Codes for establishing a connection. See the next section for more info.

If you're unable to send or receive invites, try reinstalling Discord.

## Friend Codes

A friend code is a 64-character code which looks something like this:
`e1072248e229339983a94684ea6de39336862f276266ccd91368655a77a7c211`

By sharing this with a friend, you're connected to them using Peer-to-Peer (P2P) networking. This relies on a few different services to coordinate sending information between you and the friend you're trying to connect to.

Unfortunately, this can fail for various reasons such as network firewalls or [NAT](https://en.wikipedia.org/wiki/Network_address_translation) configured in your router. If you're on a corporate network, or possibly another network you don't own yourself, it might be using an incompatible type of NAT (e.g. symmetric NAT).

You can try configuring your router to use an Open NAT configuration. Otherwise it may be best to try the connecting using a Direct IP if you're experiencing these problems.

### For improved networking reliability...

Please consider [donating on Patreon](https://www.patreon.com/metastream). Having more funding leads to more options for improving networking infrastructure. With enough support, a relay server option could be provided for users who fail to connect.

## Direct IP

Using your public IP address, a friend can connect directly to your Metastream session. To get your public IP address, you can [search on Google for "my ip"](https://www.google.com/search?q=my+ip).

This is generally the most reliable method of connecting to a friend, but it does require forwarding ports.

### Port forwarding

Here's a guide for [how to set up port forwarding on a router](https://www.wikihow.com/Set-Up-Port-Forwarding-on-a-Router). The required port to forward is TCP 27064. This should be the destination port if your router specifies.

### Hamachi

[Hamachi](http://www.vpn.net/) is an alternative tool you can use to establish Direct IP connections without forwarding ports.

## More help

If none of the above works for you, we might also be able to help out in the #support channel of the [Metastream Discord community](https://discord.gg/nfwPRb9).
