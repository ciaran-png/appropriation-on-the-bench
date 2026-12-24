# Appropriation on the bench

> This note is based on my NYU capstone paper, *Appropriation or Refusal: What a Volunteer Movement Gains and Loses When It Takes Up Generative AI* (Trevino, 2026). The idea of appropriation, the history and the research cited here come from that paper and its sources; applying them to hardware is what is new.

Over the past two weeks I have been opening up appliances, lights, trackers and wearables and publishing local integrations for them. There are eleven so far, all MIT licensed. Once set up, none of them needs a vendor account, a subscription or an internet connection to run. (A few ask for one step in the vendor's app during setup, and their READMEs say which.)

This note is about the trade behind how they are made.

## Two kinds of machine

Between 1778 and 1780, machine wreckers in Lancashire drew a line. As the historian Eric Hobsbawm (1952) tells it, they spared spinning jennies of twenty-four spindles or fewer and broke the larger ones, which were fit only for factories (p. 62). A small jenny could stand in a cottage and stay in a family's hands. Their fight was not against gears and thread. Hobsbawm calls it resistance to the machine "in the hands of the capitalist" (p. 62): a fight over whether a tool would live in the home on the worker's terms, or make the home answer to a factory.

Most consumer hardware sold today is small enough to work on its own, and is wired to a factory anyway. A refrigerator, a leak detector, a carpenter's tool tag or a heart-rate strap does its real work on a few square centimeters of silicon right in front of you. Then the firmware ties that work to a remote server. A leak detector with a thermometer soldered to its board reports only "normal" or "alerting". A tool tag keeps its coin cell's charge inside an app that wants a sign-in and your location. A strap puts the pulse in your own wrist behind a yearly membership.

The models I use on my bench to help free those devices sit on the other side of the Lancashire line. They are factory machines in the strict sense. They run in company data centers none of us own, under terms none of us voted on, and they were trained largely on public writing and public code that the public was never given a stake in.

Refusing to touch them is one fair answer. Appropriation, the other answer my capstone weighs, means using a tool built for someone else's purposes for your own (Trevino, 2026). Here it means using a machine built on someone else's terms to cut the wires that tie smaller machines to someone else's servers.

## Why hardware breaks the usual trap

When you hand human work, like outreach or logistics, to a company's model, you keep paying rent on the trade. You depend on the company's servers again next month. You work inside whatever speech rules the owner sets (Feenberg, 2002, p. 183; Trevino, 2026). And the people around you lose the slow practice that builds their own skill and trust (Han, 2014, p. 8; Tufekci, 2017, p. 75).

Decoding a closed hardware protocol has a different shape. You need the factory machine once.

On the bench, models help me read FCC filings, line up radio captures and voltage readings, and write test suites in a day instead of a month. During that day I am working on the model owner's terms, and what I capture passes through its servers. What goes public is scrubbed: hardware addresses, serial numbers and personal paths come out before a file enters a public repository, and every repository carries the script that checks for them (`scripts/audit_no_secrets.py`).

What comes out at the end of the day is not an AI tool. It is plain Python or an ESPHome configuration, with no model in the path and no API key. Once the protocol is written down and tested, what the integration reads from the device in your kitchen or on your wrist no longer depends on Samsung's servers, or WHOOP's, or anyone else's. If every one of those servers shut down tomorrow, it would keep reading through a Bluetooth proxy in your hallway.

You borrow the large factory machine once to turn a tethered product back into a twenty-four-spindle tool, and then you put the factory machine down.

None of this gets anyone out of the system. Feenberg (2002) calls the room people already have to act inside a technical system their margin of maneuver, and argues that they can change a technology by widening it (p. 174). He also warns that where companies run the system, that room shrinks to small tactical moves (p. 183). A local integration is one of those moves, and I won't pretend it is more. The company still designs the device and still owns the model, and I am still working inside both. But the margin is a little wider than it was, and it stays wider after the factory machine is put down.

## Not leaving the knowledge with one person

There is still a loss to watch for. When one person uses a model to do work that used to take a group, the understanding of how the work is done can end up in one head, and leave when that person steps back. That is what my capstone found in the one case it studies (Trevino, 2026).

Two rules in these repositories push against that:

1. **Write down the protocol, not just the code.** Where I open hardware, I write out the pinouts, baud rates, register maps and voltage readings, and the early guesses that turned out wrong. Where the work is over radio, I write out the frame layouts and byte tables. Anyone maintaining or forking this later should be able to do it with a multimeter, a Bluetooth scanner and the docs, without my bench or a model.
2. **Never let a model's polish stand in for proof.** Models can make wrong answers look finished (Dell'Acqua et al., 2026, p. 414). Each README separates what was recorded on real hardware from what was inferred from protocol research, and says when a screenshot comes from a simulated device. What I could not check is left out, switched off by default, or marked unverified. If your unit sends bytes my code did not expect, the hardware wins.

## Why the bench harness itself stays closed for now

The integrations are public. The automated radio harness I use to map new devices is not.

On a wired board, physical custody proves itself: you cannot clip a probe to copper through drywall. Over Bluetooth or sub-GHz radio in an apartment building, a neighbor's device and your own arrive at the same antenna. Active probing can kick a phone off a wearable, set off a tracker's speaker, or write to registers nobody has mapped. Today, if someone tells an agent "this device is mine, map it," the model has no physical way to check.

I'm sure others will build similar benches soon enough. Until ownership can be proven in hardware rather than promised in chat, keeping the harness shut and giving away the finished local decoders is the trade I can live with.

Take the code, check the byte tables against your own gear, and send a scrubbed diagnostics file if I got a frame wrong.

With love,

Ciarán

## References

Dell'Acqua, F., McFowland, E., III, Mollick, E., Lifshitz, H., Kellogg, K. C., Rajendran, S., Krayer, L., Candelon, F., & Lakhani, K. R. (2026). Navigating the jagged technological frontier: Field experimental evidence of the effects of artificial intelligence on knowledge worker productivity and quality. *Organization Science, 37*(2), 403–423. https://doi.org/10.1287/orsc.2025.21838

Feenberg, A. (2002). *Transforming technology: A critical theory revisited* (2nd ed.). Oxford University Press. https://doi.org/10.1093/oso/9780195146158.001.0001

Han, H. (2014). *How organizations develop activists: Civic associations and leadership in the 21st century*. Oxford University Press. https://doi.org/10.1093/acprof:oso/9780199336760.001.0001

Hobsbawm, E. J. (1952). The machine breakers. *Past & Present, 1*, 57–70. https://doi.org/10.1093/past/1.1.57

Trevino, C. (2026). *Appropriation or refusal: What a volunteer movement gains and loses when it takes up generative AI* (Version 1.0) [Undergraduate capstone paper, New York University]. Zenodo. https://doi.org/10.5281/zenodo.25593730

Tufekci, Z. (2017). *Twitter and tear gas: The power and fragility of networked protest*. Yale University Press. https://www.twitterandteargas.org

## License and citation

This note is © 2026 Ciarán Trevino and licensed under [CC BY 4.0](LICENSE): share it, translate it or build on it, as long as you give credit. The integrations it describes live in their own repositories under the MIT license.

To cite it:

Trevino, C. (2026). *Appropriation on the bench* (Version 1.0). Zenodo. https://doi.org/10.5281/zenodo.25594192
