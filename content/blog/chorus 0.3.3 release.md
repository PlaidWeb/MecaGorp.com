Title: Chorus v0.3.3 released, and some thoughts
Author: fluffy
Author-url: https://beesbuzz.biz/
Tag: chorus
Tag: specification
Tag: rambling
Tag: Join the Chorus
UUID: d7cf7f38-2ab7-40ac-84eb-1ada67e38fb3
Entry-ID: 30
Date: 2026-12-14 23:25:51-08:00

The [chorus specification](/chorus/) has been updated to [v0.3.3](/chorus/0.3.3). This is a minor update, but there are some things to discuss with it.

### Changelog

The full diff can be seen [on GitHub](https://github.com/PlaidWeb/Chorus/compare/v0.3.2...v0.3.3). In summary:

* It is now recommended that the root element link to the human-readable version of the specification
* Some clarification of well-structured non-synchronized lyrics
* Some clarification of `media` links in an access-controlled context

A full explanation of the rationale behind these changes follows.

.....

### Root element linking to the human-readable specification

This change is made in reference to a recurring situation that has come up a few times now. Someone decides to write some software that consumes a Chorus feed, and they just look at an example feed and use their best guess at what the feed means; nothing points them to the actual specification, and as a result, ad-hoc weirdness occurs.

This has been especially bad in the age of AI-driven development, but in this case I do not directly blame AI development, as since the formal schema has yet to be defined, there's not been any encouragement towards people referencing the specification. Even if the formal schema *were* defined, it still wouldn't fill them in on details on what the document format even *means*; for example, the [structural relationship](31#structure) is not immediately obvious by looking at a feed, nor would there be any way of explaining that in a schema.

(Of course, the formal schema *would* link to the human-readable specification, but since it doesn't yet exist, there's nowhere for that link to live!)

I hope that this change makes the details more clear to potential implementors.

### Lyric text

This one is pretty easy; [lyric text](31#track) must be written out in full. This is in keeping with the standards of mainstream digital streaming platforms; the lyrics are meant to be read alongside the music (or potentially be able to be automatically synchronized), and having things like "`(repeat 2x)`" or the like aren't a good user experience.

Unlike DSP standards, Chorus *does* allow for annotations, e.g. indicating a change in singer, or marking things like `[instrumental]` or indicating whether a stanza is a verse or a chorus or the like. This does potentially impact automated tools that would be working with lyrics, but it feels like an okay compromise, and by formalizing the bracket notation that at least indicates that automated tools should not treat bracket text as sung lyrics.

### Media links and access control

This change doesn't actually affect the structure or content of a feed directly, but it does clarify an aspect of how the data is to be presented and used.

At this moment, the biggest publisher of Chorus *by far* is [Mirlo](https://mirlo.space/). Their goal in supporting Chorus is to ease interoperability with trusted partners, such as [Fairplayer](https://fairplayer.band/). As such, they currently require API keys for actually playing the media (which, in turn, are only provided as HLS streams), which is totally reasonable! However, the stream URLs being visible has led to some friction with some other folks who have been trying to implement Chorus, and this has led to a bit of confusion on both ends.

As such, the specification now clarifies that media links should only be visible to feed consumers who have demonstrated that they have access to them. For example, if you need to provide a [bearer token](https://datatracker.ietf.org/doc/html/rfc6750) in order to access a media URL, then you also need to provide an equivalent bearer token when retrieving the Chorus feed itself in order to see those links to begin with.

One thing this enables is the idea of having, say, a 30-second preview be all that's presented in the feed for folks who don't have authenticated access to the feed, or having no media presented at all.

Hopefully this also makes the overall intention of a Chorus feed more clear to folks.

### A point of clarification about Chorus in general

The idea behind Chorus is that it exists as an interchange format that makes it easier for musicians and publishers thereof to provide content to well-behaved applications, with whatever level of permission the publisher feels comfortable with, while also providing mechanisms to make it easier for a greater ecosystem of artist-supporting applications to emerge.

For example, as a musician, I always get very annoyed every time some new independent music platform appears, but in order to engage with it I'd have to go through all the work of uploading my stuff and re-tagging it ad infinitum. This is a lot of work and can be quite excruciating, and it means every new release has even more work for me to do every time. This is not sustainable.

With [my own music](https://sockpuppet.band/) I am totally fine with people being able to listen to my music for free and without limitations, ideally as a try-before-you-buy thing, and making any other use of the music as long as it abides by its license. I am not *too* worried about people just randomly downloading my entire catalog and collecting it without any consideration; this has definitely happened multiple times (and in my media renditions I make it clear that it isn't the intention, as the preview mp3 files have ID3 tags to that effect) but I take the viewpoint that letting people listen to (or even download) my music in full at reduced quality means they're going to hopefully engage with it and talk about it with their friends. I also subscribe to the notion that if you can hear it online, you can download or copy it in some way anyway, and trying to apply DRM or authentication thinking to everything means you're limiting peoples' ability to preview music and adding a lot of complication that can still be gotten around by someone dedicated enough.

However, not everyone is willing to put this much trust into the general public, and the recent prevalence of AI-written and AI-operated code has led to a situation where people will just prompt their agentic coding system to download all the music from a website, and the agent figures it out pretty readily. Some of them are scraping Faircamp sites, and some of them are scraping Chorus feeds, and they are doing this without consent or permission or even basic consideration for musicians' rights and preferences. And this is not okay!

One *particularly* egregious end-user application (that caused a *considerable* amount of discourse in my circles) was even so bold as to display a complaint about Mirlo requiring an API key for actually listening to streams, as if this was a defect in Mirlo's implementation and an unnecessary barrier to the application, whose author saw as totally well-intentioned.

So, I want to clarify that Chorus as a format is *not* meant to make it easy for people to download a catalog *en masse* and without permission. It is, ideally, meant as a means for independently-operated music sites to discover independent music and interoperate with music publishers' catalogs. But it is absolutely fine (and intended) for there to be some sort of required peering agreement (such as an API key or an OAuth flow) between platforms and publishers, for example, and for musicians to be able to restrict which peers have access to the music.

It's also *vitally* important that catalog receivers be built with the intention of collecting money from listeners and distributing it to musicians in a fair and equitable manner, and that linear receivers at *least* provide promotion for the musicians, as well as distributing any generated income (ad revenue, subscription fees, etc.) back to the musicians. (See [the Chorus FAQ](10#linear) for an explanation of what's meant by "catalog" vs. "linear" receivers.)

I do think it'd be great if a lot of musicians would opt to keep their content freely-listenable to all, but I absolutely do not want musicians to feel like they *must* do that in order to benefit from (or participate in) Chorus. In the case of musicians who opt to require a peering agreement, it should also be possible for consent to be revoked from any peer that is found to be behaving badly.

It's also important for application authors to understand the difference between exposure and stealing. Ingesting a musician's catalog on the behalf of someone who already knows about that musician is not exposure, nor does it help with promotion in any way whatsoever. And, of course, even when exposure does happen, that doesn't pay the rent.

### Federation and peering

The overall shape I see for these systems is for a Chorus receiver to be run as a community instance, and to track that community's listening habits, and then distribute money to the publishers on some regular cadence. There are [a few proposed mechanisms](19) for this (written in the abstract). I also see a case for a Chorus receiver to be an ingestion flow for an Internet radio station --- again, with the *full consent* of the publishers of the music.

In one view of how this might work, a protocol similar to [Indie Auth Ticketing](https://indieweb.org/Ticketing_for_IndieAuth) could be used for a receiver to automatically request a bearer token, and then musicians having the option as to whether to make their music available to said receiver. A distributed trust system could emerge for allowlist/blocklist/graylisting of new peers; for example, automatically allowing receivers that have shown good behavior in the greater network, or automatically rejecting or withdrawing consent from ones who don't. (This is well-worn territory in the world of [Mastodon](https://joinmastodon.org/), for example, with several shared lists of instances to federate with or defederate from.)

### In conclusion

I hope that this clears up some misconceptions about Chorus, and that these minor specification changes will help to prevent (or at least mitigate) future misconceptions.
