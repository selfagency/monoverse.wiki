The recent six-hour Facebook outage, which affected billions of people who rely upon Facebook, Whatsapp, and Instagram's communications channels for their livelihoods, reinforces the need for a resilient decentralized Internet. But convincing people who have spent the last decade-and-a-half inside Big Tech's walled gardens to stake out on their own is hard, if not improbable. Present solutions are lacking. For one, most of these solutions require a greater technical sophistication than your average end-user possesses. For another, outside the walled gardens, there are too many distinct services to keep track of let alone make use of, each with their own idiosyncrasies. 

Monoverse aims to lower the barriers to decentralization by creating a convenient, united platform for managing one's identity, relationships, personal data, and digital payments online. Monoverse embraces the [principles](https://indieweb.org/principles) set forth by the [IndieWeb](https://indieweb.org/) community and [Unhosted manifesto](http://unhosted.org/). It takes the best ideas from [Freedom Box](https://freedombox.org), [NextCloud](https://nextcloud.com/), [Mastodon](https://mastodon.social/), and [Metamask](https://metamask.io/) and combines them into one simplified interface that any user comfortable with applications like Facebook and Twitter should find familiar. The project embraces the Linux philosophy paradoxically: It aims to do one thing and to do it well — onboard humanity to the decentralized Internet, whatever it takes.

One major difference between Monoverse and other projects in the ActivityPub ecosystem, or "Fediverse," is that Monoverse is designed with zero trust in mind and is therefore intended to serve only one person per instance. This choice was inspired in large part by Thomas Sileo's [Microblog.pub](https://github.com/tsileo/microblog.pub). Services such as Mastodon and Diaspora are geared towards hosting entire communities with hundreds and thousands of users. In addition to the cost and maintenance burden administrators bear under this model, they also have access to and legal responsibility for individuals' private credentials and conversations. In a one-person-per-instance model, each individual becomes responsible for their own credentials and their own data, neither of which leave their Monoverse. Application developers are then free to use the distributed authentication and data storage system of their choice (such as IndieAuth, Solid, remoteStorage, and Ethereum) to grant access to their services.

Monoverse's secure service cluster, which can be packaged as a virtual machine image, container pods, or disk image, is comprised of free and open-source software which will provide:

- A secure VPN ingress to one's private Monoverse with encrypted egress to the Internet. 
- A [distributed file system](https://github.com/chrislusf/seaweedfs/) with support for remote access via Fuse, WebDAV, or the S3 API, automatically replicated and pinned to the [IPFS](https://ipfs.io/) network and optionally one's S3-compatible provider of choice.
- A [distributed database system](https://www.cockroachlabs.com/) for internal application data.
- An identity server with support for [OpenID](https://openid.net/), [IndieAuth](https://indieauth.net/), [Webfinger](https://datatracker.ietf.org/doc/html/rfc7033), [FOAF](http://www.foaf-project.org/), [Solid](https://solidproject.org/), and [remoteStorage](https://remotestorage.io).
- A crypto wallet with support for Ethereum, Cosmos, and Stellar-compatible dapps and web payments.
- An [email server](https://docker-mailserver.github.io/docker-mailserver/) with support for SMTP, IMAP, DKIM, DMARC, SPF, and autodiscovery.
- A CalDAV/CardDAV server for calendar and contact management.
- A personal media server with support for DLNA and BitTorrent transfers.
- An automation server with support for webhook-triggered serverless functions and a user-managed crontab.
- And the pièce de résistance: A web application server which consists of a single platform for managing one's public profile, personal microblog, static website, universal inbox (for email and feeds), chats, personal information (contacts, calendar, notes, passwords, dapp connections), payments, torrents, and automation. 

All services will be preconfigured with optimal security settings which more sophisticated users can directly alter via secure shell. End-users will be provided with an installer to guide them through the process of installing and configuring Monoverse on their personal device or dedicated server. The distributed file and database systems allow for replication across datacenters and availability zones for failover in case of service disruption.

Monoverse aims to be future-proof and censorship-resistant by being available no matter how people connect to the Internet — and even without it. It will support traditional Internet protocols as well as new decentralized Web3 technologies, and even P2P stacks that can operate wirelessly when the Internet goes down. With this in mind, Monoverse's public services will be made available via secure Internet gateway as well as via IPFS, onion router, and Web3 mixnets. Its microblog will publish to and its universal inbox will assemble content from ActivityPub, Diaspora, Atom/RSS feeds, JSON feeds, Ethereum smart contracts, Gemini (Gopher 2.0), email, and Scuttlebutt — an offline networking protocol — and its chat client will support WebRTC, XMPP, IRC, Mumble, Matrix, and Scuttlebutt as well.

Instead of managing multiple applications and visiting numerous websites to stay in touch with your family, community, and the world, the whole Internet now comes right to you, in just one place: Your Monoverse.

Visitors to an individual's Monoverse will be greeted by their customizable user profile page and microblog (or optionally, their static website) through which they can subscribe to a user's feed via their medium of choice. Visitors will also be able to contact an individual directly through their Monoverse via WebRTC or text chat (if so desired by the user). Microblog interactions will appear in the user's universal inbox. Users will have the ability to block individual visitors and subscribers or entire domains (in the vein of Mastodon) in the event of abuse.

There is a place for a multiuser edition, to come at a later phase, which will potentially be made available as a commercial product to support the development of the open-source project. The multiuser edition would enable:

- Multiple users, obviously.
- Active Directory with support.
- Support for SMB and Git.
- Network filter and traffic analysis.

However the present goal is to focus on the individual use case.