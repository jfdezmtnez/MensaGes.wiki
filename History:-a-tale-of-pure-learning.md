# Context
Back in 1995, two young students of telecommunications engineering, were approached by a friendly neighbour who was investing in a startup local courier agent. They were looking for a software to manage their small business and were intimidated by the prices demanded by commercially available solutions.

Our 2 brave engineers-to-be, driven by their enthusiasm, ignorance and foolishness, accepted the challenge as a way to learn and master the C programming language, building the whole application from scratch on their own. As usual with this kind of projects, changing customer requirements, poor design choices and lack prior developer experience led our brave team to encounter several challenging technical issues, thus allowing them to truly learn many valuable lessons as programmers.

# Development Tools
## Hardware
* PC1: 80486 processor with 8MB of RAM & 850 MB HDD
* PC2: 80286 processor with 1MB of RAM & 40 MB HDD

## Software
* OS: MS-DOS 6.22
* IDE: Borland Turbo C 7.0 & Borland Turbo Pascal 7.0

# Timeline (approx.)
* 1994/10: With some rough specifications for required functions. Our team started defining the different structs required to hold the relevant data. Their initial approach was to use files to store all data using raw read/write of data in the structs.
* 1994/12: Initial menu structure and first alpha version covering core features.
* 1995/03: First beta running in production environment - Dell Optiplex Pentium machine.
* 1995/06: Addition of several features and growth of data to be managed in production caused lack of memory issues. Introduction of auxiliary index files and data files partitioning & archiving mitigated the problem.
* 1996/11: The *great bug*. After deploying the last updates, the production system started to show corrupt data and crashed randomly. 1 month of furious debugging attempts - compile options, instruction sets, traces - turned out to be a futile effort. The issue could be reproduced only on PC1, but not on PC2. Defeated and lost, our team was convinced that the cause was a yet to be found rogue pointer. With time pressing on the customer side, they saw only one way to move forward: port everything to *Pascal*.
* 1996/01: The Pascal porting was successfully delivered and worked fine in production. Sacrificing some of the clever visual tricks implemented in the C version. Everybody was happy for some time.
* 1996/03: One of the developers had an epiphany: the cause of *great bug* was not really a bug...
  * A change in the data structs that had not been appropriately managed to convert pre-existing data files.
  * PC2 was not crashing at the time because it was always using empty data files to work.
  * PC1 and production stations, were using production data files.
    * Corrupt data was being read from files that had been written with different struct sizes.
    * Crashing was cause by attempts to read beyond file size.
* 1996/06: v1.0 Last compiled version. Initial attempt to introduce a crude form of licensing.

# Lessons learned
1. Define specifications as early and clearly as humanly possible.
2. Start by designing the full architecture, workflow and data.
3. Research available tools & components that can be reused to handle parts of the application. 
4. Do not write a single line of code until you have performed thoroughly points 1..3.
5. Every change to the data model must include a migration task for pre-existing data.
6. C is powerful and dangerous. Pascal is robust but limiting.
7. If only we had known anything about Databases when we started...