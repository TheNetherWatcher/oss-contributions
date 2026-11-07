# Open-source contributions

One commit per pull request I've opened in public open-source projects, oldest first. Each commit message carries the repo, type, status, what the change does and how. Details live under `prs/<owner>/<repo>/<number>.md`.

**148 PRs** across **82 repos** — 91 merged, 36 open, 21 closed-unmerged

By type: bug 70, performance 28, test 15, feature 15, docs 7, ci-build 3, refactor 3, dead-code 3, security 2, other 1, deps 1

| Date | Repo | Type | Status | PR |
|---|---|---|---|---|
| 2026-11-06 | unicode-rs/unicode-segmentation | performance | open | [Add an ASCII fast path to Graphemes::next](https://github.com/unicode-rs/unicode-segmentation/pull/191) |
| 2026-11-06 | jedib0t/go-pretty | performance | open | [text: skip escape code parsing when only measuring or trimming](https://github.com/jedib0t/go-pretty/pull/448) |
| 2026-11-06 | charmbracelet/bubbles | performance | open | [perf(viewport): cache line widths for soft wrapping](https://github.com/charmbracelet/bubbles/pull/1083) |
| 2026-11-06 | npm/node-semver | performance | open | [fix: parse each version once in sort and rsort](https://github.com/npm/node-semver/pull/948) |
| 2026-11-06 | quickjs-ng/quickjs | performance | open | [Skip normalization of latin1 strings in localeCompare and normalize](https://github.com/quickjs-ng/quickjs/pull/1896) |
| 2026-11-06 | faker-js/faker | performance | closed-unmerged | [refactor(module): reuse one Faker instance per FakerCore in standalone functions](https://github.com/faker-js/faker/pull/4260) |
| 2026-11-04 | charmbracelet/x | performance | open | [perf(ansi): count printable ASCII directly in StringWidth](https://github.com/charmbracelet/x/pull/1025) |
| 2026-11-04 | nltk/nltk | performance | open | [Speed up edit_distance with bit-parallel Levenshtein](https://github.com/nltk/nltk/pull/4017) |
| 2026-11-04 | NaturalNode/natural | performance | open | [Speed up LevenshteinDistance and spellcheck corrections](https://github.com/NaturalNode/natural/pull/798) |
| 2026-11-01 | craffel/pretty-midi | performance | merged | [Speed up remove_invalid_notes and pitch bends in synthesize](https://github.com/craffel/pretty-midi/pull/269) |
| 2026-11-01 | levitsky/pyteomics | performance | merged | [Speed up coverage_mask with str.find and a difference array](https://github.com/levitsky/pyteomics/pull/229) |
| 2026-11-01 | sheredom/utf8.h | performance | open | [Add ASCII fast paths to hot string functions](https://github.com/sheredom/utf8.h/pull/151) |
| 2026-11-01 | MIT-LCP/wfdb-python | bug | merged | [Plot annotations outside the signal at zero](https://github.com/MIT-LCP/wfdb-python/pull/623) |
| 2026-11-01 | MIT-LCP/wfdb-python | bug | merged | [Select ann2rr intervals by time in the record](https://github.com/MIT-LCP/wfdb-python/pull/622) |
| 2026-11-01 | MIT-LCP/wfdb-python | performance | merged | [Read remote FLAC files with fewer requests](https://github.com/MIT-LCP/wfdb-python/pull/621) |
| 2026-11-01 | MIT-LCP/wfdb-python | ci-build | merged | [Use towncrier for changelog entries](https://github.com/MIT-LCP/wfdb-python/pull/620) |
| 2026-10-31 | MIT-LCP/wfdb-python | bug | merged | [Keep missing values missing in resample_sig](https://github.com/MIT-LCP/wfdb-python/pull/615) |
| 2026-10-31 | MIT-LCP/wfdb-python | bug | merged | [Allow None for annotations without notes in wrann](https://github.com/MIT-LCP/wfdb-python/pull/614) |
| 2026-10-31 | MIT-LCP/wfdb-python | bug | merged | [Fix correct_peaks for peaks near the start of the signal](https://github.com/MIT-LCP/wfdb-python/pull/613) |
| 2026-10-31 | ClickHouse/ClickHouse | performance | open | [Make the regexp analyzer's POSIX named class lookup linear](https://github.com/ClickHouse/ClickHouse/pull/128394) |
| 2026-10-31 | MIT-LCP/wfdb-python | bug | merged | [Fix rr2ann with times and with a symbol column](https://github.com/MIT-LCP/wfdb-python/pull/612) |
| 2026-10-31 | MIT-LCP/wfdb-python | bug | merged | [Include the right edge of the search window in correct_peaks](https://github.com/MIT-LCP/wfdb-python/pull/611) |
| 2026-10-31 | MIT-LCP/wfdb-python | performance | merged | [Use NumPy for the digital range check in check_sig_cohesion](https://github.com/MIT-LCP/wfdb-python/pull/610) |
| 2026-10-31 | MIT-LCP/wfdb-python | bug | merged | [Read units containing any non-whitespace characters](https://github.com/MIT-LCP/wfdb-python/pull/609) |
| 2026-10-31 | MIT-LCP/wfdb-python | bug | merged | [Keep invalid samples invalid in smooth_frames](https://github.com/MIT-LCP/wfdb-python/pull/608) |
| 2026-10-31 | MIT-LCP/wfdb-python | performance | merged | [Pack format 16, 24 and 32 samples without per-byte arrays](https://github.com/MIT-LCP/wfdb-python/pull/607) |
| 2026-10-31 | MIT-LCP/wfdb-python | bug | merged | [Match each test annotation at most once in compare_annotations](https://github.com/MIT-LCP/wfdb-python/pull/606) |
| 2026-10-31 | MIT-LCP/wfdb-python | bug | merged | [Reject aux notes that can't be written in wrann](https://github.com/MIT-LCP/wfdb-python/pull/605) |
| 2026-10-31 | MIT-LCP/wfdb-python | bug | merged | [Fix resample_sig for signals starting with NaN](https://github.com/MIT-LCP/wfdb-python/pull/604) |
| 2026-10-31 | MIT-LCP/wfdb-python | bug | merged | [Check that QRS indices are increasing in compute_hr](https://github.com/MIT-LCP/wfdb-python/pull/603) |
| 2026-10-31 | biopython/biopython | performance | open | [Make Nexus CharBuffer tokenizing linear instead of quadratic](https://github.com/biopython/biopython/pull/5397) |
| 2026-10-31 | MIT-LCP/wfdb-python | bug | merged | [Use the last RR interval in compute_hr](https://github.com/MIT-LCP/wfdb-python/pull/601) |
| 2026-10-31 | MIT-LCP/wfdb-python | bug | merged | [Fix parameter handling in csv_to_wfdb](https://github.com/MIT-LCP/wfdb-python/pull/600) |
| 2026-10-31 | MIT-LCP/wfdb-python | bug | merged | [Fix record name and add write_dir in csv2ann](https://github.com/MIT-LCP/wfdb-python/pull/599) |
| 2026-10-31 | MIT-LCP/wfdb-python | test | merged | [Document and test what the XQRS backsearch skip relies on](https://github.com/MIT-LCP/wfdb-python/pull/598) |
| 2026-10-31 | MIT-LCP/wfdb-python | performance | merged | [Skip already-rejected peaks in XQRS backsearch](https://github.com/MIT-LCP/wfdb-python/pull/596) |
| 2026-10-31 | microsoft/onnxruntime | performance | open | [[CPU] Speed up sub-byte DequantizeLinear (int4/uint4/int2/uint2)](https://github.com/microsoft/onnxruntime/pull/33784) |
| 2026-10-31 | pytorch/ao | performance | open | [[X86] Use VNNI kernels for DA8W4 linear on AVX512-VNNI CPUs without AMX (30-170x)](https://github.com/pytorch/ao/pull/5045) |
| 2026-10-31 | pyannote/pyannote-core | performance | open | [perf: sweep-line Timeline.co_iter and Timeline.segmentation (~26x faster DER on long files)](https://github.com/pyannote/pyannote-core/pull/116) |
| 2026-10-30 | jedib0t/go-pretty | bug | open | [text: format pre-epoch timestamps in time transformers](https://github.com/jedib0t/go-pretty/pull/444) |
| 2026-10-30 | jedib0t/go-pretty | bug | open | [progress: promote unit on rounding and handle negative values in FormatNumber](https://github.com/jedib0t/go-pretty/pull/443) |
| 2026-10-30 | tmewett/BrogueCE | bug | open | [Drop a freed captive's item where it is beckoned or teleported to](https://github.com/tmewett/BrogueCE/pull/969) |
| 2026-10-30 | sympozium-ai/sympozium | bug | merged | [fix(web): address MCP servers in their own namespace](https://github.com/sympozium-ai/sympozium/pull/696) |
| 2026-10-30 | The-PR-Agent/pr-agent | refactor | merged | [refactor(providers): share the get_languages percentage helper](https://github.com/The-PR-Agent/pr-agent/pull/4521) |
| 2026-10-30 | The-PR-Agent/pr-agent | bug | merged | [fix(providers): validate suggestion line ranges in Gerrit, Gitea and CodeCommit](https://github.com/The-PR-Agent/pr-agent/pull/4520) |
| 2026-10-30 | zerobrewhq/zerobrew | performance | merged | [perf(zb_io): cache fontconfig's fc-cache output between installs](https://github.com/zerobrewhq/zerobrew/pull/491) |
| 2026-10-24 | temporalio/sdk-typescript | security | closed-unmerged | [fix(core-bridge): bump rustls-webpki to 0.103.16 (RUSTSEC-2026-0382)](https://github.com/temporalio/sdk-typescript/pull/2581) |
| 2026-10-24 | apache/camel-k | feature | open | [Fix #6912: Add Spring RabbitMQ KEDA scaler mapping](https://github.com/apache/camel-k/pull/6913) |
| 2026-10-24 | commons-app/apps-android-commons | refactor | merged | [Reuse LocationPermissionsHelper for the location-off dialog in ContributionController](https://github.com/commons-app/apps-android-commons/pull/7160) |
| 2026-10-24 | jaraco/inflect | bug | open | [Raise BadNumValueError from number_to_words for inf and nan](https://github.com/jaraco/inflect/pull/297) |
| 2026-10-22 | LaurenzV/hayro | security | open | [hayro-jbig2: Limit the number of cells in a halftone grid](https://github.com/LaurenzV/hayro/pull/1597) |
| 2026-10-22 | ron-rs/ron | bug | merged | [Serialise very large and very small floats in exponent notation](https://github.com/ron-rs/ron/pull/638) |
| 2026-10-22 | getting-things-gnome/gtg | bug | merged | [fix(browser): don't let backend infobars expand vertically](https://github.com/getting-things-gnome/gtg/pull/1389) |
| 2026-10-22 | neoforged/NeoForge | bug | open | [[26.1] Fix mod list appearing empty when searching while scrolled](https://github.com/neoforged/NeoForge/pull/3686) |
| 2026-10-22 | elabftw/elabftw | bug | closed-unmerged | [bug/minor: profile: make attachments filters work](https://github.com/elabftw/elabftw/pull/7640) |
| 2026-10-22 | obi1kenobi/cargo-semver-checks | feature | merged | [Add minor lint: `function_added`](https://github.com/obi1kenobi/cargo-semver-checks/pull/1779) |
| 2026-10-22 | json5/json5 | bug | merged | [Fix error positions on line terminators](https://github.com/json5/json5/pull/411) |
| 2026-10-22 | r1chardj0n3s/parse | bug | merged | [Fix %z pattern to match only offsets strptime accepts](https://github.com/r1chardj0n3s/parse/pull/266) |
| 2026-10-17 | helix-editor/helix | feature | open | [cue: update grammar to tree-sitter-cue v0.2.0](https://github.com/helix-editor/helix/pull/16389) |
| 2026-10-17 | actix/actix-web | docs | merged | [docs: note on_connect must be called before bind](https://github.com/actix/actix-web/pull/4341) |
| 2026-10-17 | obi1kenobi/cargo-semver-checks | feature | merged | [add pub_static_became_hidden_const lint](https://github.com/obi1kenobi/cargo-semver-checks/pull/1765) |
| 2026-10-17 | neoforged/NeoForge | dead-code | merged | [Remove dead hasAmmo parameter from ArrowLooseEvent](https://github.com/neoforged/NeoForge/pull/3662) |
| 2026-10-17 | GoogleChrome/modern-web-guidance-src | deps | merged | [deps: remove unused vertex-sdk, cheerio and @types/minimatch](https://github.com/GoogleChrome/modern-web-guidance-src/pull/2098) |
| 2026-10-17 | zeroc-ice/ice | dead-code | merged | [Remove dead IceStorm and IceGrid property names](https://github.com/zeroc-ice/ice/pull/6870) |
| 2026-10-17 | celery/celery | dead-code | merged | [Remove unused AQLQueryError import from arangodb backend](https://github.com/celery/celery/pull/10878) |
| 2026-10-17 | elabftw/elabftw | bug | merged | [bug/minor: uploader: show the real error when a file is too big](https://github.com/elabftw/elabftw/pull/7622) |
| 2026-10-17 | mikefarah/yq | bug | open | [fix(toml): escape control characters in strings and keys](https://github.com/mikefarah/yq/pull/2927) |
| 2026-10-17 | mikefarah/yq | bug | open | [fix(hcl): encode hex, octal and underscored numbers correctly](https://github.com/mikefarah/yq/pull/2925) |
| 2026-10-17 | mikefarah/yq | bug | open | [fix(toml): decode local date, time and datetime values](https://github.com/mikefarah/yq/pull/2923) |
| 2026-10-16 | Velocidex/velociraptor | bug | merged | [Bugfix: Copy and Save Collection used truncated parameters](https://github.com/Velocidex/velociraptor/pull/5085) |
| 2026-10-16 | TanStack/db | bug | closed-unmerged | [fix(db): report compareOptions mismatch in orderBy index warning](https://github.com/TanStack/db/pull/2193) |
| 2026-10-16 | Mathics3/mathics-core | bug | merged | [Riffle: insert a non-list separator only between elements](https://github.com/Mathics3/mathics-core/pull/2017) |
| 2026-10-16 | opendataloader-project/opendataloader-pdf | bug | merged | [fix(markdown): write list labels without a duplicate marker](https://github.com/opendataloader-project/opendataloader-pdf/pull/805) |
| 2026-10-16 | rtk-ai/rtk | bug | open | [fix(init): don't say Codex was not installed when the hook was not checked](https://github.com/rtk-ai/rtk/pull/4601) |
| 2026-10-16 | mitsuhiko/minijinja | bug | merged | [fix(filters): don't indent blank CRLF lines in indent](https://github.com/mitsuhiko/minijinja/pull/972) |
| 2026-10-16 | labstack/echo | bug | open | [fix(ip): strip IPv6 zone before parsing IPs in ExtractIPFromXFFHeader](https://github.com/labstack/echo/pull/3180) |
| 2026-10-16 | ludo-technologies/pyscn | bug | merged | [fix(analyzer): exclude isolated modules from coupling averages](https://github.com/ludo-technologies/pyscn/pull/854) |
| 2026-10-16 | obi1kenobi/cargo-semver-checks | feature | merged | [add pub_static_became_const lint](https://github.com/obi1kenobi/cargo-semver-checks/pull/1761) |
| 2026-10-13 | floci-io/floci | bug | merged | [fix(ec2): reject reserved IPv4 ranges for VPC CIDR blocks](https://github.com/floci-io/floci/pull/5559) |
| 2026-10-12 | floci-io/floci | bug | merged | [fix(ec2): enforce VPC IPv4 CIDR block association restrictions](https://github.com/floci-io/floci/pull/5510) |
| 2026-10-12 | more-itertools/more-itertools | performance | open | [perf: skip impossible block counts in set_partitions](https://github.com/more-itertools/more-itertools/pull/1325) |
| 2026-10-12 | floci-io/floci | bug | merged | [fix(ec2): reject VPC IPv4 prefixes outside /16 to /28](https://github.com/floci-io/floci/pull/5495) |
| 2026-10-11 | floci-io/floci | bug | merged | [fix(ec2): reject subnet IPv4 prefixes outside /16 to /28](https://github.com/floci-io/floci/pull/5439) |
| 2026-10-10 | unoplatform/uno | bug | open | [fix(shapes): Default Stretch to Fill for Ellipse/Rectangle subclasses](https://github.com/unoplatform/uno/pull/25188) |
| 2026-10-10 | seaweedfs/seaweedfs | bug | merged | [s3api: validate ListObjectVersions max-keys and honor max-keys=0](https://github.com/seaweedfs/seaweedfs/pull/11703) |
| 2026-10-10 | seaweedfs/seaweedfs | bug | merged | [s3api: accept max-keys up to 2147483647 and cap list pages at 1000](https://github.com/seaweedfs/seaweedfs/pull/11702) |
| 2026-10-10 | repowise-dev/repowise | bug | merged | [fix(core): classify test-helpers and test-utils directories as test support](https://github.com/repowise-dev/repowise/pull/3257) |
| 2026-10-10 | repowise-dev/repowise | bug | merged | [fix(doc-drift): resolve GitHub's suffixed anchors for repeated headings](https://github.com/repowise-dev/repowise/pull/3256) |
| 2026-10-10 | floci-io/floci | bug | merged | [fix(ec2): allocate endpoint IPv4 addresses within the subnet prefix](https://github.com/floci-io/floci/pull/5385) |
| 2026-10-10 | mxsm/rocketmq-rust | refactor | merged | [[ISSUE #11367]♻️Clarify consumer mutation result and report type names](https://github.com/mxsm/rocketmq-rust/pull/11376) |
| 2026-10-10 | Revolutionary-Games/Thrive | bug | merged | [Fix dividing cell not giving compounds to the copy before processes have run](https://github.com/Revolutionary-Games/Thrive/pull/7365) |
| 2026-10-10 | jedib0t/go-pretty | bug | merged | [text: keep wrapped lines within wrapLen when a wide rune would overflow](https://github.com/jedib0t/go-pretty/pull/435) |
| 2026-10-10 | henrygd/beszel | bug | merged | [fix(agent): widen NVMe unsafe_shutdowns to uint](https://github.com/henrygd/beszel/pull/2583) |
| 2026-10-10 | dgilland/pydash | bug | merged | [Fix floor and ceil precision errors for float inputs](https://github.com/dgilland/pydash/pull/294) |
| 2026-10-10 | dgilland/pydash | bug | merged | [Fix retry jitter accumulating across attempts](https://github.com/dgilland/pydash/pull/293) |
| 2026-10-10 | dgilland/pydash | bug | merged | [Fix number_format separator placement for negative numbers](https://github.com/dgilland/pydash/pull/292) |
| 2026-10-09 | ayourtch-llm/fakelinux | bug | closed-unmerged | [Fix fork child SIGBUS from glibc return probe; fix stale epoll test layout](https://github.com/ayourtch-llm/fakelinux/pull/2) |
| 2026-10-09 | huginn/huginn | feature | merged | [Select the UI locale through the LOCALE environment variable](https://github.com/huginn/huginn/pull/3781) |
| 2026-10-09 | clastix/kamaji | feature | open | [feat(certs): graceful ServiceAccount key rotation](https://github.com/clastix/kamaji/pull/1340) |
| 2026-10-09 | elabftw/elabftw | feature | merged | [feat: steps: jump from a step to its link in the main text](https://github.com/elabftw/elabftw/pull/7589) |
| 2026-10-09 | kando-menu/kando | feature | merged | [🎉 Add "Send TCP Message" action](https://github.com/kando-menu/kando/pull/1573) |
| 2026-10-09 | agent-of-empires/agent-of-empires | ci-build | closed-unmerged | [feat(docker): publish an aoe-server image per release](https://github.com/agent-of-empires/agent-of-empires/pull/4341) |
| 2026-10-09 | python-poetry/tomlkit | bug | merged | [Write ESC as \^[ instead of the TOML 1.1-only \e escape](https://github.com/python-poetry/tomlkit/pull/641) |
| 2026-10-09 | r1chardj0n3s/parse | bug | merged | [Resolve year-less strftime formats against the current year](https://github.com/r1chardj0n3s/parse/pull/256) |
| 2026-10-09 | Nano-Collective/nanocoder | bug | merged | [fix(hooks): expand $FILE in formatter and hook commands on Windows](https://github.com/Nano-Collective/nanocoder/pull/1695) |
| 2026-10-09 | 0x676e67/wreq-python | feature | merged | [feat(proxy): enable system proxy support by default](https://github.com/0x676e67/wreq-python/pull/643) |
| 2026-10-09 | detekt/detekt | feature | merged | [Report redundant internal modifier on constructors of internal classes](https://github.com/detekt/detekt/pull/9789) |
| 2026-10-09 | theskumar/python-dotenv | bug | open | [fix: don't let a variable without a value mask the environment in expansion](https://github.com/theskumar/python-dotenv/pull/728) |
| 2026-10-09 | r1chardj0n3s/parse | bug | open | [Parse zero-precision exponents formatted without a decimal point](https://github.com/r1chardj0n3s/parse/pull/255) |
| 2026-10-02 | vimeo/psalm | bug | merged | [Reset $_SESSION after session_unset()](https://github.com/vimeo/psalm/pull/12087) |
| 2026-10-02 | matomo-org/matomo | bug | open | [Strip www from site host when generating cookie domain and setDomains](https://github.com/matomo-org/matomo/pull/25429) |
| 2026-10-02 | vimeo/psalm | docs | merged | [Docs: mention that findUnusedCode is on by default in v6](https://github.com/vimeo/psalm/pull/12085) |
| 2026-10-02 | python-humanize/humanize | bug | open | [Fix intcomma returning scientific notation for large floats](https://github.com/python-humanize/humanize/pull/432) |
| 2026-10-02 | mahmoud/boltons | bug | closed-unmerged | [Pick the bytes2human unit after rounding](https://github.com/mahmoud/boltons/pull/525) |
| 2026-09-14 | dotnet/runtime | performance | open | [Add int/long vectorized fast paths to MemoryExtensions multi-value search methods](https://github.com/dotnet/runtime/pull/133853) |
| 2026-09-12 | Xoshbin/asyar | feature | merged | [feat(agents): add Copy Last Response action to the chat ⌘K palette](https://github.com/Xoshbin/asyar/pull/746) |
| 2026-09-12 | vllm-project/aibrix | ci-build | closed-unmerged | [[Misc] Use explicit Area field as primary source for area/* labels](https://github.com/vllm-project/aibrix/pull/2715) |
| 2026-09-12 | OWASP/API-Security | docs | merged | [docs(it): translate GUIDs and authorization note for API1:2023](https://github.com/OWASP/API-Security/pull/172) |
| 2026-09-12 | refined-github/refined-github | bug | closed-unmerged | [AI SPAM](https://github.com/refined-github/refined-github/pull/10083) |
| 2026-09-12 | refined-github/refined-github | bug | closed-unmerged | [AI SPAM](https://github.com/refined-github/refined-github/pull/10082) |
| 2026-09-12 | wemake-services/django-modern-rest | performance | closed-unmerged | [Cache negotiation header_value -> parser/renderer class resolution](https://github.com/wemake-services/django-modern-rest/pull/1470) |
| 2026-09-12 | mxsm/rocketmq-rust | docs | merged | [[ISSUE #10542]📝Make queue selector examples safe for empty queues and negative IDs](https://github.com/mxsm/rocketmq-rust/pull/10558) |
| 2026-09-12 | wemake-services/django-modern-rest | feature | closed-unmerged | [Support customizable schema generation parameters for pydantic and msgspec plugins](https://github.com/wemake-services/django-modern-rest/pull/1469) |
| 2026-09-12 | mxsm/rocketmq-rust | test | merged | [[ISSUE #10541]🧪Cover client log-filter TTL and operation ID boundaries](https://github.com/mxsm/rocketmq-rust/pull/10557) |
| 2026-09-12 | wemake-services/django-modern-rest | other | closed-unmerged | [Allow bool fields in dmr.openapi.objects to accept None](https://github.com/wemake-services/django-modern-rest/pull/1468) |
| 2026-09-12 | mxsm/rocketmq-rust | test | merged | [[ISSUE #10540]🧪Cover remote offset memory reads and topic snapshot isolation](https://github.com/mxsm/rocketmq-rust/pull/10556) |
| 2026-09-12 | mxsm/rocketmq-rust | test | merged | [[ISSUE #10539]🧪Cover missing message bodies and multi-dispatch path rejection](https://github.com/mxsm/rocketmq-rust/pull/10555) |
| 2026-09-12 | wemake-services/django-modern-rest | performance | closed-unmerged | [Pre-compute @modify headers and cookies at endpoint build time](https://github.com/wemake-services/django-modern-rest/pull/1467) |
| 2026-09-12 | mxsm/rocketmq-rust | test | merged | [[ISSUE #10538]🧪Cover ClientError ownership conversion and typed source retention](https://github.com/mxsm/rocketmq-rust/pull/10554) |
| 2026-09-12 | wemake-services/django-modern-rest | performance | closed-unmerged | [Improve performance of _run_checks and _run_async_checks](https://github.com/wemake-services/django-modern-rest/pull/1466) |
| 2026-09-12 | wemake-services/django-modern-rest | feature | closed-unmerged | [Support default values for TypeVar in controller type var inference](https://github.com/wemake-services/django-modern-rest/pull/1465) |
| 2026-09-12 | mxsm/rocketmq-rust | test | merged | [[ISSUE #10537]🧪Cover ProcessQueue message storage at integer offset boundaries](https://github.com/mxsm/rocketmq-rust/pull/10553) |
| 2026-09-12 | wemake-services/django-modern-rest | feature | closed-unmerged | [Support customizing operation_id generation](https://github.com/wemake-services/django-modern-rest/pull/1464) |
| 2026-09-12 | mxsm/rocketmq-rust | test | merged | [[ISSUE #10536]🧪Cover recovery after malformed client trace records](https://github.com/mxsm/rocketmq-rust/pull/10552) |
| 2026-09-12 | mxsm/rocketmq-rust | test | merged | [[ISSUE #10535]🧪Cover optional reply metadata and reply body ownership](https://github.com/mxsm/rocketmq-rust/pull/10551) |
| 2026-09-12 | mxsm/rocketmq-rust | test | merged | [[ISSUE #10533]🧪Cover DNS grammar boundaries in legacy NameServer targets](https://github.com/mxsm/rocketmq-rust/pull/10550) |
| 2026-09-12 | mxsm/rocketmq-rust | test | merged | [[ISSUE #10532]🧪Cover conjunction of multiple producer queue filters](https://github.com/mxsm/rocketmq-rust/pull/10549) |
| 2026-09-12 | mxsm/rocketmq-rust | test | merged | [[ISSUE #10531]🧪Cover client route conversion permission and master filtering](https://github.com/mxsm/rocketmq-rust/pull/10548) |
| 2026-09-12 | mxsm/rocketmq-rust | test | merged | [[ISSUE #10530]🧪Cover offset snapshot round trips and malformed queue keys](https://github.com/mxsm/rocketmq-rust/pull/10547) |
| 2026-09-12 | mxsm/rocketmq-rust | test | merged | [[ISSUE #10529]🧪Cover ControllableOffset freeze and overwrite semantics](https://github.com/mxsm/rocketmq-rust/pull/10546) |
| 2026-09-12 | mxsm/rocketmq-rust | bug | merged | [[ISSUE #10528]🐛Return None instead of panicking when last slash follows first dot](https://github.com/mxsm/rocketmq-rust/pull/10545) |
| 2026-09-12 | mxsm/rocketmq-rust | test | merged | [[ISSUE #10534]🧪Cover malformed and failed client offset responses](https://github.com/mxsm/rocketmq-rust/pull/10544) |
| 2026-09-12 | mxsm/rocketmq-rust | test | closed-unmerged | [[ISSUE #10534]🧪Cover malformed and failed client offset responses](https://github.com/mxsm/rocketmq-rust/pull/10543) |
| 2026-09-05 | pola-rs/polars | performance | open | [perf(rust): Sort Categorical lexically via map -> sort -> unmap](https://github.com/pola-rs/polars/pull/29172) |
| 2026-09-05 | processing/p5.js | docs | merged | [fix broken emoji-key links in readme](https://github.com/processing/p5.js/pull/9140) |
| 2025-05-17 | antgroup/echomimic_v2 | docs | closed-unmerged | [Minor typo in the release dates fixed](https://github.com/antgroup/echomimic_v2/pull/173) |
| 2025-04-27 | deepbrainai-research/float | docs | closed-unmerged | [Added Colab notebbok for testing, after checking the outputs](https://github.com/deepbrainai-research/float/pull/8) |
| 2024-10-18 | PixArt-alpha/PixArt-sigma | bug | closed-unmerged | [Fixed error when calculating latents using VAE](https://github.com/PixArt-alpha/PixArt-sigma/pull/151) |
