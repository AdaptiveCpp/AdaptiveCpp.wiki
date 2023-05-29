
Name proposals:

Note some of the guidelines that were used to find the previous name Open SYCL. These guidelines, while not set in stone, are probably reasonable:
* From the old name hipSYCL, we have learned that it can be dangerous to focus on some technical aspect in the name. Technical aspects, the architecture, or even focus of the project may change over time, leading to names that can be outdated. We don't want to make the same mistake twice.
* Similarly, names that can potentially limit the project's future growth by assigning it to some particular niche are not desirable. For example, focusing on the HPC or academic use case.
* It is also unclear whether a name is beneficial that employs some pun based on SYCL (e.g. biSYCL, uniSYCL etc), as such a name could also be perceived as too playful and not fitting for one of the three major SYCL implementations - a tool that wants to attract serious production usage.
* We've therefore decided to focus on what the project needs for the future: A strong community that is open and welcoming to new users and contributors outside of our existing team, such that the project is ultimately carried by more shoulders, can develop quicker, and be more resilient. Open SYCL was our choice to express this.

Some weaker arguments:
* Having SYCL in the name is good for search engines, and continuity with the old name hipSYCL
* In principle names of similar letter count as hipSYCL make it easier to transition to the new name, as logo, slide layout, code formatting etc can mostly remain the same.


# LibreSYCL

Pro:
* Expresses similar focus as Open SYCL
* Association with other well-respected open source projects like LibreOffice, LibreSSL may provide reputation boost similar to Open SYCL

Con:
* Does not roll off the tongue easily
* May be associated with LibreOffice projects?
  * There are also other projects like LibreSSL.

# SYCLibre

Pro:
* Same focus as Open SYCL/LibreSYCL names
* Rolls off the tongue easily ("si-co-li-bre")
* Pick a new puntastic name, get a mascot for free!
   * "Colibri" is a word used in some languages to refer to hummingbirds, which are known to be cute

Con:
* Unclear pronunciation
   * ? ~is it? Doesn't look worse than SYCL itself itself
      * Everybody in the SYCL world at least knows how to pronounce SYCL. Due to the shared L between SYCL and Libre though, I would genuinely not know how to pronounce it. At least to me the additional "o" in the pronunciation seems pretty surprising.
* Why prefer it over LibreSYCL, which also provides the reputation boost due to well-respected naming scheme LibreX?
   * Pronunciation is easier and ends up having a bit more personality? Avoids the association mentioned above

# CommunitySYCL

Pro:
* Similar focus as Open SYCL

Con:
* Very long

# UniSYCL (universal SYCL)

Pro:
* Short and easy to pronounce

Con:
* Misinterpretation as "university SYCL"?
* Maybe too playful pun?
* Two steps back from triSYCL?
* I'm not sure the pun and association with unicycle is desirable. Unicycles are unstable, require expert knowledge to use, and are exclusively for entertainment, not for production. All these things seem like the opposite of what we want to be.
* The "uni" can be misinterpreted as focusing on one particular thing, when in fact we support probably more compilation flows than any other implementation.

# FreeSYCL

Pro:
* Similar focus as OpenSYCL/LibreSYCL

Con:
* Maybe too generic?

# FreiSYCL

Pro:
* Same as FreeSYCL

Con:
* German branding may be undesired for a project that wants to grow and also attract international contributors?

# LightSYCL

Pro:
*

Con:
* May be perceived as a "simplified SYCL", as opposed to to a full-fledged SYCL implementation

# OmniSYCL

Pro:
* Looks similar to Open SYCL
* Expresses generality

Con:
* Confusion with Omni-Path?
  * I'm not sure the omni-prefix is that tied to Omni-Path. E.g. there's also OmniOS.
* There's already https://www.omnigroup.com/ with products that are named OmniSomething. Not sure how well-known these are and if there's a potential for confusion.

# beSYCL
Pro:
* Short
* Sounds "open" and "libre"

Con:
* May sound too much like beOS
* I'm unsure if people would understand what the name is about at first glance.

# LibSYCL

Pro:
* Expresses similar focus as Open SYCL (`Lib` is an abbreviation for `Libre`)
* Rolls off the tongue easily, as hipSYCL does

Con:
* May not be evident that `Lib` comes from `Libre`
* `Lib` is generally used as abbreviation for `library`. That might be associated with library-only, one type of compilation flow that we support as the only major SYCL implementation. We do also support more powerful compilation flows, so that name might be perceived as downplaying our capabilities.

# upSYCL

Pro:
* positive connotation: upcycling
* * reflects the current state of the project: reuse existing low-level backends by building something better on top of them
* * * but it's open to interpretation, so we're not locked into this meaning
* * * That is already no longer really true with the single-pass compiler.
* pun-ny, but not too obvious.
* short, easy to pronounce (up-sickle), easy to remember, similar to hipSYCL.
* Meaning: universal portable SYCL
* * can be changed later, depending on project direction: Universal/Unified/Ultra; Portable/Performant/Perfect/Popular; Uni-Pass.
* Unique (Google only finds a few small cafés; unlikely to have trademark clash in a completely different field)

Con:
* meaning not immediately clear
* If we want up to have a meaning as acronym for up, this meaning must be clearly communicated. Otherwise, what is the point of that additional meaning? That however would mean that the meaning cannot be changed later that easily.
* Would it be pronounced u-p-SYCL or up-SYCL?
* As first impression, might seem pretty random and not very engaging?

# anySYCL

Pro:
* 3 letters -> hipSYCL code formatting not impacted
* focus on universality

Con:
* some people might tie it in with AnyDSL (though, how many ppl know that..? :))
* "just any SYCL implementation" might have a negative connotation?

# OurSYCL (Open, Universal & Robust SYCL)

Pro:
* Meaning: Open, Universal, Robust SYCL. Additionally, also strongly emphasizes the community. This makes this name touch a lot of aspects that are important to us - more than most of the other suggestions.
* Nobody can refer to the project without verbally joining the community, making the name extremely inclusive. A good property for a project seeking to broaden its user/contributor base
* Very easy to remember
* 3 letters -> hipSYCL code formatting not impacted
* While not being a pun per se, the name is a bit "fun" and meme-y

Con:
* Will it be taken seriously?
   * It worked for MySQL
* Due to the mentioned side effect, we should check with Khronos whether they have marketing concerns with that name

# UltraSYCL

Pro:
* Ultra literally means beyond, so this focuses on the implementation being very modern and testing out new approaches
* Additionally, it is a very bold name that claims some kind of greatness

Con:
* Does it sound immature?
   * Worked for UltraSparc :-)


# HyperSYCL

Pro:
* Hyper literally means above, so this focuses on the implementation being very modern and testing out new approaches
* Additionally, it is a very bold name that claims some kind of greatness
* Implies performance
* Looks and sounds similar to hipSYCL, so creates a clear continuity while being distinct.

Con:
* Even more immature than UltraSYCL?
*

# FastSYCL

Pro:
* Easy to remember
* Clear meaning
* Name is likely to attract users and contributors

Con:
* We better deliver really good performance, otherwise the name can also be a burden!


# Fa(s)SYCL

Pro:
* Pun for fascicle, "A separately published instalment of a book or other printed work" 
* F: Free or FOSS;  A: ? ; S: ?

Con:
* Too literary, runs the risk of becoming an esoteric name


# FO(S)SYCL

Pro:
* Trivial expansion of the abbreviation is (F)ree and (O)pen Source SYCL

Con:
* Possible issues with other SYCL implementations, since they're also open source?
   * This applies also already to the current name, Open SYCL. I think that implementation names do not claim exclusivity, and this also applies to the other implementations: E.g. ComputeCpp does not claim it's better suited for compute than other implementations, and Data Parallel C++ does not claim to be the only implementation supporting data parallelism.

# VerSYCL

Pro:
* Wordplay on the versatile German [verb-prefix 'ver-'](https://yourdailygerman.com/german-prefix-ver-explained/).
* Opens up the possibility of using the name as a verb :) 
* In English, it is a pun for versicle, "a short sentence said or sung by the minister in a church service, to which the congregation gives a response".

Con:
* No idea what the abbreviation VER would stand for


# SYCLis

Pro:
* Pun for the bird, Sicalis

Con:
* Not convinced about having the abbreviation at the back

# SmartSYCL

Pro:
* Implies the goal of a modern SYCL implementation with clever approaches without being too specific about it

Con:
* 

# MaxSYCL

Pro:
* Bold name, implies to be a "maximum" among SYCL implementations (while allowing a lot of other interpretations)

Con:
*

# OptiSYCL

Pro:
* Bold name, implies to be an "optimum" among SYCL implementations (while allowing a lot of other interpretations, such as optimal performance)
* Probably easily understood & easy to promote
* Looks similar to OpenSYCL

Con:
* Maybe a bit difficult to pronounce due to the pt consonant cluster?

# OSYCL or O-SCYL or SYCL-O

Pro:
* Can be interpreted as many things (optimum, open, omni) 
* Easy to pronounce [o-sickle]

Con:
* 