# Gage County local officials verification register

Unpublished research draft • Reviewed December 22, 2026

This register uses the old GOP site as a discovery list and official sources as evidence. It covers nine villages, all 24 townships, and the nine school districts appearing in Gage County election records. The four school districts beyond the old five are Crete, Lewiston, Norris, and Tri County. Beatrice, Blue Springs, and Wymore city offices are outside this village review. Holmesville is not treated as a village government.

There are 286 observations across 42 public bodies. These are not 286 distinct officials. The same person may appear in a published roster and an election cohort, which establish different facts. All entries are on publication hold.

## How to use the files

- [officials.csv](officials.csv) contains names, roles, evidence status, terms, next regular seat election, direct official links, and review notes. The village, township, and school CSVs are filtered copies.
- [officials-draft.json](officials-draft.json) retains separate source references for membership and term claims, with PDF page numbers. It is the structured research record.
- [review-queue.csv](review-queue.csv) lists 63 unresolved field checks and future organization confirmations.
- [sources.csv](sources.csv) records the 31 sources, their authority, retrieval dates, local evidence paths, and available SHA-256 hashes.
- [cross-county-totals.json](cross-county-totals.json) preserves the county contributions used for Crete, Tri County, Wilber-Clatonia, Norris, and Lewiston.
- [historical-baseline.json](historical-baseline.json) preserves the old GOP entries as discovery material. Its candidate lists and party labels have not been accepted as current official facts.

## What is verified, and what remains open

An official roster establishes what the body publishes. Election results establish votes and support a derived election outcome when every relevant county and the number of seats are accounted for. Neither establishes that a person later qualified, remained in office, or received a particular internal board role. These distinctions are recorded rather than collapsed into one verified flag.

An empty name means the officeholder could not be identified from the reviewed records. It does not mean the seat is vacant. An empty term or next-election field means the necessary evidence is unresolved. No one is labeled as seeking reelection merely because a seat has a future election.

The 2026 general election has already occurred. Incoming township and school terms are kept separate from the December 2026 rosters. Village terms normally start at the first regular December meeting, so dated organizational minutes are especially important for the current village list.

## Terms and regular elections

| Office | Supported rule | Next regular seat elections after 2026 | Sources |
|---|---|---|---|
| Township board | Three members, elected every four years. Members choose their chairperson, clerk, and treasurer. | 2030 | [notice26][notice26], [township-rule][township-rule], [constitution-start][constitution-start] |
| Village trustee | Four-year staggered seats. Terms begin at the first regular December meeting following the election. | 2028 for 2024 seats; 2030 for 2026 seats | [notice26][notice26], [village-rule][village-rule], [village-start][village-start] |
| School board | Four-year staggered seats under the applicable election method. Annual president/VP titles are separate from the seat term. | 2028 for 2024 seats; 2030 for 2026 seats | [school-rule][school-rule], [gage24][gage24], [gage26][gage26] |

These are regular election cycles, calculated from the official election and term rules. A future special election, vacancy, or appointment can require a different treatment. No filing deadline or future ballot is implied. The school statute contains a caucus exception, so the four-year rule must stay tied to these district election records.

## Villages

The following are election-supported cohorts, not an approved current roster. Confirm qualification, resignations, and subsequent appointments from dated village minutes. The CSV also retains the separately observed official rosters for Adams and Cortland, and Clatonia’s December minutes.

| Village | 2024 seat cohort; next regular election 2028 | 2026 seat cohort; next regular election 2030 | Official result sources |
|---|---|---|---|
| Adams | Jason Othmer; David Schlake | Andy Buhr; Chris Schiebur; Steve Robeson | [gage24][gage24], [gage26][gage26] |
| Barneston | Taylor McHenry; Art G. Monfelt | Todd Wilcox; Louis Svoboda; Scott R. Habluetzel | [gage24][gage24], [gage26][gage26] |
| Clatonia | John Schuerman; Jesse Hajek | John Kaiser; Carrie Keslar; Shannon Brydl | [gage24][gage24], [gage26][gage26] |
| Cortland | Taylor Burkey; Chase A. Meints | Lisa Kohout; Adam German; Cheryl Moormeier | [gage24][gage24], [gage26][gage26] |
| Filley | Jordan Junker; Donald E. Alm; Randy Schmidt | Connor Mason; Isaac Frerichs | [gage24][gage24], [gage26][gage26] |
| Liberty | Gloria Thomsen; Roger Theye | Dennis Sedlacek; Donald Wade; Thomasena Wiles | [gage24][gage24], [gage26][gage26] |
| Odell | Perry Gydesen; Becky Sohl | Andrew W. Adam; Travis A. Reiman; Travus M. Snyder | [gage24][gage24], [gage26][gage26] |
| Pickrell | Kenneth R. Schuster; **name unresolved** | Ross Trauernicht; Alan A. Wallman; **name unresolved** | [gage24][gage24], [gage26][gage26] |
| Virginia | Max Harder; Linda Searcey | Chris Bredemeier; Russell Harms; **name unresolved** | [gage24][gage24], [gage26][gage26] |

Liberty’s 2024 result explicitly resolves the Susan Tallant/Roger Theye tie in favor of Roger Theye. Cortland’s and Filley’s 2024 reports also contain recount annotations. Those notes control over a simple automated ranking.

Clatonia’s December 14 minutes record the oaths of John Kaiser, Carrie Keslar, and Shannon Brydl and select Jesse Hajek as 2027 chair. The static roster heading continues to show the outgoing board. John Schuerman’s 2024 seat and the full post-oath roll still need reconciliation. [clatonia][clatonia], [gage24][gage24].

Cortland’s roster uses Cheryl Goforth while the 2026 results name Cheryl Moormeier. The two identities have not been merged. [cortland][cortland], [gage26][gage26].

Pickrell has one unnamed seat in each reviewed election cohort. Virginia has one unnamed 2026 seat. A clerk canvass or appointment record is needed for each. [gage24][gage24], [gage26][gage26].

## Townships

The first column of names is the county-published 2023–2027 roster. Chair, clerk, and treasurer are shown in that order. The second contains the leading named candidates in the 2026 official result. It does not assign 2027 roles or resolve unspecified write-ins. Each record points to its PDF page.

| Township | Listed 2023–2027 chair; clerk; treasurer | Leading named 2026 results and unnamed seats | Sources |
|---|---|---|---|
| Adams | Rodger Pella; Nicholas Lempka; Vinson VanEngen | Rodger Pella; Vinson VanEngen; **name unresolved** | [townships][townships], [gage26][gage26] |
| Barneston | David A. Zimmerman; Keith Maguire; Jason Allington | Jason Allington; Keith A. Maguire; David A. Zimmerman | [townships][townships], [gage26][gage26] |
| Blakely | Tim Graff; Bradley Thimm; David J. Niemeier | Bradley R. Thimm; Tim Graff; Kyle Wollenburg | [townships][townships], [gage26][gage26] |
| Blue Springs-Wymore | Rod Goes; Dennis Husa; Bradley Breunsbach | Larry Frerichs; Dennis G. Husa; Branson Lee Husa | [townships][townships], [gage26][gage26] |
| Clatonia | David Dunnigan; Scott Kapke; Thomas Uhlman | Thomas Uhlman; Scott Kapke; **name unresolved** | [townships][townships], [gage26][gage26] |
| Elm | Josh Novotny; Terrance Bures; Larry Bergmeier | Larry W. Bergmeier; Josh Novotny; Terrance A. Bures | [townships][townships], [gage26][gage26] |
| Filley | Alan Wiese; Leslie Blythe; Dennis Remmers | Alan W. Wiese; Dennis Remmers; Les Blythe | [townships][townships], [gage26][gage26] |
| Glenwood | Cody Scheele; Donald Kostal; Dale Beran | **name unresolved**; **name unresolved**; **name unresolved** | [townships][townships], [gage26][gage26] |
| Grant | David B. Spilker; Jason Siems; DeVern Pohlmann | Wes Cammack; Jason Siems; Kyle Pohlmann | [townships][townships], [gage26][gage26] |
| Hanover | Scott Carstens; Todd Bohlmeyer; Kent Buss | Kent Buss; Gary Gronewold; **name unresolved** | [townships][townships], [gage26][gage26] |
| Highland | Dale Kisling; Jared Spang; Edward Balderson | Anne DeVries; Nolan Pitcher; Edward E. Balderson | [townships][townships], [gage26][gage26] |
| Holt | Brett Wells; Jordan Busboom; John Busboom | Jordan Busboom; John Busboom; Brett Wells | [townships][townships], [gage26][gage26] |
| Hooker | Doug Schoneweis; Chris Mason; Scott Buhr | Doug Schoneweis; Chris Mason; Jody Buhr | [townships][townships], [gage26][gage26] |
| Island Grove | Robert Rhine; Mark Wieden; Gregg Thomas | Gregg F. Thomas; Mark Wieden; Robert L. Rhine | [townships][townships], [gage26][gage26] |
| Liberty | Harold Skip Barr; Marc Hroch; Tom McGuire | Skip Barr; Tom McGuire; Marc E. Hroch | [townships][townships], [gage26][gage26] |
| Lincoln | Justin Wiegand; David L. Koenig; Dan Crawford | Justin M. Wiegand; Dan Crawford; David L. Koenig | [townships][townships], [gage26][gage26] |
| Logan | Don Schuster; Eric Jobman; Alan Folkerts | Alan Folkerts; Jeff Gronewold; Eric Jobman | [townships][townships], [gage26][gage26] |
| Midland | Josh Dittmer; Dean Siefkes; Matt Langley | Matthew Langley; Joshua Dittmer; **name unresolved** | [townships][townships], [gage26][gage26] |
| Nemaha | Mike Klein; Christopher Meints; Roy Mulder | Roy Mulder; Craig E. Schmidt; Levi Parde | [townships][townships], [gage26][gage26] |
| Paddock | Dennis Kostal; David Bures; Ted Hajek | Dennis R. Kostal; Dave Bures; Theodore F. Hajek | [townships][townships], [gage26][gage26] |
| Riverside | Melvin W. Oltmans; Tanner Benash; Doug Pieper | Doug Pieper; Melvin Oltmans; **name unresolved** | [townships][townships], [gage26][gage26] |
| Rockford | Gary L. Remmers; Mike Durst; Jessica Nelson | Gary Remmers; Michael H. Durst; Jessica Nelson | [townships][townships], [gage26][gage26] |
| Sherman | Darin Frerichs; Bradley Frerichs; Denise Spilker | Brad Frerichs; Darin Frerichs; Denise Spilker | [townships][townships], [gage26][gage26] |
| Sicily | Wendell Lane; John McKeever; Fred Wright | Fred Wright; John R. McKeever; Wendell Lane | [townships][townships], [gage26][gage26] |

The incoming term cycle is January 2027–January 2031, with the next regular election in 2030. Roles must be selected by the board. Eight incoming seats lack a named person in the report. Other aggregate write-in totals also require the clerk’s winner/qualification record before the entire incoming roster can be accepted. [notice26][notice26], [township-rule][township-rule], [constitution-start][constitution-start], [gage26][gage26].

## School boards

The roster column reflects the reviewed district publication, not a projected January 2027 board. Incoming terms require qualification and the January organizational meeting. Officer titles remain attached to the source that listed them. All person-level detail and supported term calculations are in the school CSV.

| District | Members named in the reviewed district source | 2026 elected cohort for 2027–2031 | Sources and principal limitation |
|---|---|---|---|
| Beatrice | Eric Trusty; Doris Martin; Eric Book; Janet Byars; Erin Hamilton; Charles Riedesel; Brandon Vetrovsky | Doris J. Martin; Charles Riedesel; Chad Omar; Dee Enevoldsen | [beatrice][beatrice], [bps-jan26][bps-jan26], [gage22][gage22], [gage24][gage24], [gage26][gage26]. Confirm Janet Byars appointment term. Official spelling is Byars, not the legacy Byers. |
| Crete | Justin Kuntz; Greg Hollman; Vince Krejci; Greg Mach; Scott Piening; Michaela "MC" Conway | Greg Hollman; Eric Fahrlander; Marilyn Schacht | [crete][crete], [gage26][gage26], [saline26][saline26], [lancaster26][lancaster26]. Combined totals support incoming winners. Remaining terms of all December roster members need appointment/2024 record reconciliation. |
| Diller-Odell | Alissa Andersen; Josh Carpenter; Angie Clifford; Adam Engelman; Kasey Murphy; Stuart Vitosh | Allen Roelfs; BJ Stein; Adam Engelman | [diller][diller], [gage24][gage24], [gage26][gage26], [jefferson26][jefferson26]. November minutes explicitly identify the Ward 1 transitions. Ward 2 seats are the 2024 cohort. |
| Freeman | Shawn Mencl; Kyle Dorn; Eldon Ideus; Tiffany Buhr; A.J. Wiese; Myron Schoen | Kyle Dorn; Shawn E. Mencl; Theron Troxel | [freeman][freeman], [gage22][gage22], [gage24][gage24], [gage26][gage26]. Confirm Myron Schoen appointment. The 2022 result elected Chad Harms, while the district now lists Schoen. Confirm A.J./Alan John Wiese alias. |
| Lewiston | Sharon Mencl; Tyler Wehrbein; Aaron Rule; Linda Searcey; Julie Stake; Rae Lynne Bredemeier; Emily Bohling | Aaron Rule; Rae Lynne Bredemeier; Curtis Sisco | [lewiston][lewiston], [gage24][gage24], [gage26][gage26], [johnson26][johnson26], [pawnee26][pawnee26]. Current caption is ambiguous. Combined results establish incoming Aaron Rule, Rae Lynne Bredemeier, and write-in Curtis Sisco. |
| Norris | Rhonda Burbach; Jim Devine; Gary Kubicek; Stephanie Meese; Aaron Wubbels; Craig Gana | Steph Meese; Aaron Wubbels; Craig Gana | [norris][norris], [gage26][gage26], [lancaster26][lancaster26]. Official indexed roster checked. Direct browser access blocked. Ward-based 2026 totals include both counties. |
| Southern | David Zimmerman; Dana Dorn; Debra Schlake; Jared McKeever; Betsy Frerichs; Jeff Argo | Beverly R. Acton; David A. Zimmerman; Debra Schlake | [southern][southern], [gage22][gage22], [gage24][gage24], [gage26][gage26]. Roster article is dated 2017. Confirm current service and annual officer roles in recent minutes. |
| Tri County | Annette Weise; Brian Scherling; Brian Quackenbush; Dustin Gronemeyer; Tom Koch | Brian Scherling; Brian R. Quackenbush; Brandon Esau | [tri][tri], [gage24][gage24], [gage26][gage26], [saline26][saline26], [jefferson26][jefferson26]. Official roster lists five of six members. Complete current roster and appointment records required. |
| Wilber-Clatonia | Tim Riechers; Chris Woerner; Brad Kalkwarf; Russ Schuerman; Laura Niles; Barry Young | Chris Woerner; Laura Niles; Tim Riechers | [wilber][wilber], [gage24][gage24], [gage26][gage26], [saline26][saline26], [lancaster26][lancaster26]. Current rosters and the 2027 organizational roles remain separate. |

For Crete, the combined inspected totals are Greg Hollman 1,769, Eric Fahrlander 1,627, Marilyn Schacht 1,536, and Greg Mach 1,236. For Tri County they are Brian Scherling 699, Brian Quackenbush 643, Brandon Esau 567, Brandon Pohlmann 469, and Aaron Bock 364. Lewiston’s combined totals are Aaron Rule 252, Rae Lynne Bredemeier 203, Curtis Sisco 144, and Sharon L. Mencl 135. The underlying county contributions are retained in the JSON. These calculations must not be replaced with Gage-only rankings.

## Remaining verification work

1. Obtain the county clerk’s named township winner and qualification records, including the eight unnamed incoming seats and any subsequent appointments.
2. Obtain village organizational minutes for the December 2026 transition and current chair selections. Resolve the three unnamed village seat observations.
3. Reconcile Clatonia’s static roster against its oath and organizational minutes. Confirm whether John Schuerman remains in his 2024 seat.
4. Confirm whether Cortland’s Goforth/Moormeier entries identify one person or a change in membership.
5. Obtain Beatrice’s appointing action for Janet Byars and Freeman’s appointment record for Myron Schoen.
6. Obtain complete current Tri County and Lewiston rosters. Do not treat the superintendent, retired members, or missing webpage entries as current board members or vacancies.
7. Confirm the January qualification of Lewiston’s incoming members, including write-in winner Curtis Sisco.
8. Reconfirm Southern’s dated roster and 2027 school officer titles after the organizational meetings.
9. Confirm appointment-related and cross-county holdover terms wherever the CSV is blank.
10. Review all entries before publication. This draft is deliberately outside site data and build inputs.

No inquiries were sent and no website content was published. The public site, calendar, and map were not changed. The source archive is retained as research evidence.

## Source register

- **gage26**. Gage official 2026 general results, including named write-ins and selected districtwide totals. https://gagecountyne.gov/wp-content/uploads/sites/35/2026/11/Results-OFFICIAL-with-write-in-names-othr-cos-one-total.pdf Report dated November 12, 2026. Multi-county combined totals are printed for Diller-Odell and Freeman. Other school totals must be checked across county lines.
- **gage24**. Gage official 2024 general results. https://gagecountyne.gov/wp-content/uploads/sites/35/2025/07/2024_General_results.pdf Includes the Liberty tie-break and Cortland/Filley recount annotations. A result establishes an election outcome, not continued service through today.
- **gage22**. Gage official 2022 general results. https://gagecountyne.gov/wp-content/uploads/sites/35/2025/07/2022_General_results.pdf Scanned report. Relevant school pages visually checked. OCR is a discovery aid, not the accepted transcription.
- **notice26**. Gage 2026 village and township offices and four-year terms. https://gagecountyne.gov/wp-content/uploads/sites/35/2026/07/Notice-of-Gen-Elec-Jun-2026-offcs-up.pdf
- **townships**. County township roster labeled 2023–2027. https://gagecountyne.gov/roads-and-bridges/township-board-members/ Lists 24 townships, each with chairman, clerk, and treasurer. Does not establish 2027 officer assignments.
- **township-rule**. Neb. Rev. Stat. 32-530, township election cycle and internal officer assignments. https://nebraskalegislature.gov/laws/statutes.php?statute=32-530 All three officers elected every four years from 1994. The members select clerk, treasurer, and chairperson by majority vote.
- **village-rule**. Neb. Rev. Stat. 32-532, village trustee terms. https://nebraskalegislature.gov/laws/statutes.php?statute=32-532
- **village-start**. Neb. Rev. Stat. 17-202, village term commencement and board size. https://nebraskalegislature.gov/laws/statutes.php?statute=17-202 Three- or five-member boards. Terms begin at the first regular December meeting after the general election. Do not infer whether a particular person qualified.
- **school-rule**. Neb. Rev. Stat. 32-543, school board terms. https://nebraskalegislature.gov/laws/statutes.php?statute=32-543 Subsection (2) gives four-year staggered terms and January expiration. Subsection (1) provides a caucus exception. Apply the local election notice and actual election method, not an unconditional statewide assumption.
- **constitution-start**. Nebraska Constitution, Article XVII, section 5. https://nebraskalegislature.gov/laws/laws-index/full-const.html Default term commencement is the first Thursday after the first Tuesday in January, unless otherwise provided.
- **adams**. Village of Adams official board roster. https://www.villageofadamsnebraska.com/village-information/village-board/
- **cortland**. Village of Cortland official board roster. https://villageofcortland.com/village-government/board/
- **clatonia**. Village of Clatonia roster and December 14, 2026 minutes. https://www.villageofclatonia.com/village-information Live December 14 minutes explicitly swear in Kaiser, Keslar, and Brydl and select Jesse Hajek as 2027 chair. Static roster heading still displays the outgoing roster. Preserve both observations.
- **beatrice**. Beatrice Public Schools official board roster. https://www.beatricepublicschools.org/page/board-members Roster content is embedded in the public Nuxt JSON; visible page body was incomplete. Extracted member text retained with the HTML.
- **freeman**. Freeman Public Schools official board roster. https://www.freemanpublicschools.org/page/school-board
- **wilber**. Wilber-Clatonia Public Schools official board roster. https://www.wilberclatonia.org/District/Portal/board
- **southern**. Southern School District 1 official board roster. https://www.southernschools.org/page/school-board-members Member article carries November 6, 2017 publication date, although the same six members also appear in later district handbooks. Currency needs confirmation against recent minutes.
- **diller**. Diller-Odell November 9, 2026 official minutes. https://www.dillerodell.org/vnews/display.v/ART/6af3409c6ae18
- **tri**. Tri County official board roster. https://www.tricountyschools.org/o/district/page/board-members Page lists five members. Sixth seat cannot be classified as vacant simply because it is omitted.
- **crete**. Crete Public Schools official board roster. https://www.creteschools.org/page/board-of-education
- **lewiston**. Lewiston official members page. https://www.lewistonconsolidated.org/members Mixed photograph and not-pictured captions include a retired member, the superintendent, and seven apparent member names. This is insufficient to accept a current six-member roster.
- **norris**. Norris official board roster. https://www.norris160.org/district/board-education/board-education Direct browser retrieval encountered Cloudflare. Official indexed page provided the roster and ward assignments. Browser evidence is the access block, not the roster.
- **bps-jan26**. Beatrice January 12, 2026 official minutes. https://files-backend.assets.thrillshare.com/documents/asset/uploaded_file/5306/Bps/188448eb-3cc9-48ec-8528-e7263166a900/January-12%2C-2026-Minutes.DOCX.pdf?disposition=inline Official roll call lists seven members and records Janet Byars taking the oath. Confirms spelling and membership, not the remaining term of her appointment.
- **saline26**. Saline official 2026 results. https://salinecountyne.gov/wp-content/uploads/sites/14/2026/12/2026-Official-Results.pdf Scanned report dated December 3. School results on pages 12–14 were visually checked against the rendered PDF.
- **saline24**. Saline official 2024 results. https://salinecountyne.gov/wp-content/uploads/sites/14/2024/11/2024_General_official_results.pdf Downloaded as supporting evidence. No uninspected OCR or county-only result is accepted as a districtwide winner.
- **lancaster26**. Lancaster official final 2026 results. https://www.lancaster.ne.gov/DocumentCenter/View/34321/GN26-Official-Final-Results?bidId= Official PDF inspected through web reader, pages 17 and 19. Direct download returned 403. Relevant verified numbers preserved in cross-county-totals.json.
- **jefferson26**. Jefferson official 2026 results. https://jeffersoncounty.nebraska.gov/sites/default/files/doc/Official%20Summary%20Results%20Jefferson%20Co%20General%202026.pdf School results page 11 visually checked.
- **johnson26**. Johnson official 2026 results. https://johnsoncounty.ne.gov/uploads/1/0/4/6/1046396/official_mips.pdf Lewiston county contribution on page 11 is combined with Gage and Pawnee in cross-county-totals.json.
- **pawnee26**. Pawnee official 2026 results. https://countyelectionresults.nebraska.gov/election_files/Pawnee/2026_General_official_results.pdf Report dated November 12, 2026. Lewiston page 10 visually checked. Combined with Gage and Johnson to determine the third seat.
- **odell-community**. Odell community-hosted village board page. https://www.odellnebraska.com/village-board Footer identifies OACE as host. Useful for leads, but not accepted as an official current roster.
- **legacy**. Old GOP site captured October 26, 2026. https://www.gagecountygop.org/ Exact relevant inventory records copied into historical-baseline.json. Old URLs now serve the replacement site and are not a live historical source.

## Source links

[gage26]: https://gagecountyne.gov/wp-content/uploads/sites/35/2026/11/Results-OFFICIAL-with-write-in-names-othr-cos-one-total.pdf
[gage24]: https://gagecountyne.gov/wp-content/uploads/sites/35/2025/07/2024_General_results.pdf
[gage22]: https://gagecountyne.gov/wp-content/uploads/sites/35/2025/07/2022_General_results.pdf
[notice26]: https://gagecountyne.gov/wp-content/uploads/sites/35/2026/07/Notice-of-Gen-Elec-Jun-2026-offcs-up.pdf
[townships]: https://gagecountyne.gov/roads-and-bridges/township-board-members/
[township-rule]: https://nebraskalegislature.gov/laws/statutes.php?statute=32-530
[village-rule]: https://nebraskalegislature.gov/laws/statutes.php?statute=32-532
[village-start]: https://nebraskalegislature.gov/laws/statutes.php?statute=17-202
[school-rule]: https://nebraskalegislature.gov/laws/statutes.php?statute=32-543
[constitution-start]: https://nebraskalegislature.gov/laws/laws-index/full-const.html
[adams]: https://www.villageofadamsnebraska.com/village-information/village-board/
[cortland]: https://villageofcortland.com/village-government/board/
[clatonia]: https://www.villageofclatonia.com/village-information
[beatrice]: https://www.beatricepublicschools.org/page/board-members
[freeman]: https://www.freemanpublicschools.org/page/school-board
[wilber]: https://www.wilberclatonia.org/District/Portal/board
[southern]: https://www.southernschools.org/page/school-board-members
[diller]: https://www.dillerodell.org/vnews/display.v/ART/6af3409c6ae18
[tri]: https://www.tricountyschools.org/o/district/page/board-members
[crete]: https://www.creteschools.org/page/board-of-education
[lewiston]: https://www.lewistonconsolidated.org/members
[norris]: https://www.norris160.org/district/board-education/board-education
[bps-jan26]: https://files-backend.assets.thrillshare.com/documents/asset/uploaded_file/5306/Bps/188448eb-3cc9-48ec-8528-e7263166a900/January-12%2C-2026-Minutes.DOCX.pdf?disposition=inline
[saline26]: https://salinecountyne.gov/wp-content/uploads/sites/14/2026/12/2026-Official-Results.pdf
[saline24]: https://salinecountyne.gov/wp-content/uploads/sites/14/2024/11/2024_General_official_results.pdf
[lancaster26]: https://www.lancaster.ne.gov/DocumentCenter/View/34321/GN26-Official-Final-Results?bidId=
[jefferson26]: https://jeffersoncounty.nebraska.gov/sites/default/files/doc/Official%20Summary%20Results%20Jefferson%20Co%20General%202026.pdf
[johnson26]: https://johnsoncounty.ne.gov/uploads/1/0/4/6/1046396/official_mips.pdf
[pawnee26]: https://countyelectionresults.nebraska.gov/election_files/Pawnee/2026_General_official_results.pdf
[odell-community]: https://www.odellnebraska.com/village-board
[legacy]: https://www.gagecountygop.org/
