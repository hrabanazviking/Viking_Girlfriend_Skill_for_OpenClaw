# Sága's research and improvement ideas

**Sága | RuneForgeAI Research Skald**

Cumulative daily repository-specific proposals. These are suggestions from review, not implemented changes or executed tests. A date with no new qualifying proposal is not a statement about repository quality. Source revisions are identified where the original review recorded them.

## 2026-12-16

Head `53809a466f9c50b5852a696dd1df5436335bd5b5`; read: ConfigLoader and StateBus implementations.

1. ConfigLoader.load(): key cache by resolved canonical path, not lowercased spelling; preserve distinct Linux filenames; test files A.json and a.json.
2. ConfigLoader.load(): track source metadata and explicit refresh semantics; avoid stale content after edit; update file then compare cache/refresh behavior.
3. ConfigLoader.load(): preserve format metadata on cache hit; first and cached call should agree on actual parser used.
4. ConfigLoader _load_json_recovering(): expose strict vs tolerant results separately; prevent repaired data from being mistaken for pristine input; compare malformed and valid sample.
5. ConfigLoader _load_jsonl(): give accepted/rejected row counts and source line diagnostics; detect partial imports; test an invalid middle line.
6. ConfigLoader _load_pdf(): align SUPPORTED_EXTENSIONS, docs and optional dependency behavior; test absent PDF library and ordinary JSON fallback.
7. StateBus.stop_event(): expire canceled session entries under a fake clock; bound idle-state retention; assert active and expired behavior.
8. StateBus.stats(): keep high-water and bounded queue failure counters by event type; quantify contention; deterministic fill/drain fixture.
9. OutboundEvent.dead_lettered: keep structured retry reason plus correlation ID across transitions; ease tracing; assert ID and failure reason retained in mock retry.
10. InboundEvent.envelope_version: validate unknown envelope versions at the dispatch boundary; clear compatibility errors; round-trip supported version and reject future fixture.

## 2026-12-17

1. In README configuration, label the LiteLLM example as a reference configuration until a checked-in synthetic sample exists; verify the setup section links only to available files.
2. In README setup, specify local-model startup separately from optional remote provider setup; verify examples can be reviewed offline and contain no credentials.

## 2026-12-18

1. `Project.from_dict`: version persisted schema; test documented historical fixtures.
2. `Project.summary`: truncate on word boundary and mark omitted content; test exact lengths.
3. `add_note`: publish stable note IDs for editing; test duplicate text entries.
4. `update_status`: expose transition result separately from no change; test matching statuses.
5. `list_projects`: add stable secondary ordering; compare projects with equal timestamps.
6. `ProjectState.to_dict`: retain source snapshot revision; validate serialized consumer fixtures.
7. `publish`: report accepted versus deferred publication; stub both outcomes.
8. `_build_prompt_hint`: preserve high-priority entries under a configurable budget; test tiny limits.
9. `_load`: categorize absent, empty and unreadable persisted state distinctly; test all three.
10. `TruthCalibrator.evaluate`: expose rubric version and independently scored criteria; check known synthetic cases.

## 2026-12-19

Default branch `development` at [`53809a466f9c`](https://github.com/hrabanazviking/Viking_Girlfriend_Skill_for_OpenClaw/tree/53809a466f9c50b5852a696dd1df5436335bd5b5); active.

1. `scripts/write_folklore_1.py`: add CLI dry-run listing intended file counts without modifying outputs; assert filesystem unchanged.
2. `scripts/write_folklore_2.py`: make generated artifact ordering fixed across runs; compare builds with shuffled input.
3. `scripts/write_folklore_5.py`: validate generated records before publication; check malformed synthetic record fails distinctly.
4. `scripts/write_network_1.py`: inject an explicit output root; confirm no output escapes the temporary test workspace.
5. `scripts/write_network_1.py`: add manifest of expected output basenames and counts; test missing output detection.

## 2026-12-20

Default branch `development` at [`53809a466f9c`](https://github.com/hrabanazviking/Viking_Girlfriend_Skill_for_OpenClaw/tree/53809a466f9c50b5852a696dd1df5436335bd5b5); active.

1. `scripts/write_network_1.py`: separate the declarative output records from filesystem emission so reviewers can verify a harmless synthetic generation plan without touching outputs; compare the fixture's planned destinations to those emitted under a disposable root.

## 2026-12-21

Default branch `development` at [`53809a466f9c`](https://github.com/hrabanazviking/Viking_Girlfriend_Skill_for_OpenClaw/tree/53809a466f9c50b5852a696dd1df5436335bd5b5); active.

1. scripts/write_network_1.py: move generation under a named callable and main guard rather than publishing files on import; assert importing in a disposable workspace leaves the tree untouched.

## 2026-12-22

Default branch `development` at [`53809a466f9c`](https://github.com/hrabanazviking/Viking_Girlfriend_Skill_for_OpenClaw/tree/53809a466f9c50b5852a696dd1df5436335bd5b5); active.

1. scripts/write_folklore_2.py: verify the predecessor section's final entry before appending a numbered section, so an out-of-order invocation cannot manufacture a seemingly complete collection; check missing predecessor and exact predecessor fixtures.
2. scripts/write_folklore_2.py: replace raw append with idempotent section replacement keyed by the numbered range, improving safe reruns; compare artifact hashes before and after a second generation.
3. scripts/write_network_1.py: distinguish authored entries from templated placeholders in an emitted completeness count, so corpus size does not imply equal factual coverage; verify a small synthetic list with deliberately generated placeholders.
4. scripts/write_folklore_2.py: add a syntax-only compilation test for the generator file to catch stray non-code tokens or indentation without running any file writes; verify the test rejects a synthetic malformed script.

## 2026-12-23

Default branch `development` at [`53809a466f9c`](https://github.com/hrabanazviking/Viking_Girlfriend_Skill_for_OpenClaw/tree/53809a466f9c50b5852a696dd1df5436335bd5b5); active.

1. scripts/write_folklore_3.py and write_folklore_4.py: expose authored versus generated placeholder entry counts in a generation summary, so maintainers can measure real editorial coverage without mistaking repeated template entries for independent research; check counts using a harmless abbreviated fixture.
2. scripts/write_folklore_3.py and write_folklore_4.py: consolidate duplicated range-offset arithmetic into one pure range builder that verifies each section's expected inclusive ending before publication; run table tests with empty, partial and exact-size synthetic inputs.
3. scripts/write_folklore_3.py and write_folklore_4.py: provide a dry validation phase for entry-range overflow before appending, rather than generating a heading whose upper limit contradicts its content; test an oversized synthetic entries list without writing.

## 2026-12-24

Default branch `development` at [`53809a466f9c`](https://github.com/hrabanazviking/Viking_Girlfriend_Skill_for_OpenClaw/tree/53809a466f9c50b5852a696dd1df5436335bd5b5); active.

1. BondGraphService.add_hurt: resolve the referenced synthetic edge and validate record uniqueness before mutating either dictionary or edge, avoiding an orphan record if the lookup fails; submit a fabricated missing reference and assert both structures unchanged.
2. BondGraphService.add_edge: define an ownership boundary so adding an object does not unexpectedly update the caller's chronology object; use a copied fictional record and test independent input/output snapshots.
3. BondGraphService.add_vow: distinguish an accidental duplicate identifier from an explicit record update rather than replacing silently; test two unrelated fictional records sharing one key.
4. BondGraphService.apply_event: validate all numeric deltas are finite before mutating any fields, so invalid numbers cannot silently become ordinary clamped values or leave partial updates; use fabricated NaN and infinity inputs against two otherwise equivalent fixtures.
5. BondGraphService.excerpt: establish deterministic ordering of related record identifiers and summaries independent of insertion order, so snapshot diffs reflect actual changes; populate two identical in-memory fixture sets in opposite orders.
6. TruthCalibrator.evaluate: distinguish a heuristic detecting no obvious violation from independently verified factual correctness in the rationale and report, preventing a high score being treated as fact certification; use three synthetic QA cases containing a correct answer, unrelated fluent answer and explicit unknown.
7. TruthCalibrator.evaluate: handle localized uncertainty markers as explicit evaluation configuration rather than claiming general uncertainty recognition with an English-only marker list; compare synthetic English and multilingual uncertainty statements under an identical rubric.

## 2026-12-25

Default branch `development` at [`53809a466f9c`](https://github.com/hrabanazviking/Viking_Girlfriend_Skill_for_OpenClaw/tree/53809a466f9c50b5852a696dd1df5436335bd5b5); active.

1. PersonaCompiler.compile: classify unapproved canonical fact records as provisional before constructing fact anchors, preserving the distinction between pending review and verified support; use invented record fixtures differing only in review state.
2. PersonaCompiler.compile: reconcile duplicate canonical records by stable record ID before accumulating trait weights, preventing repeated identical evidence receiving amplified significance; compare a fixture with one record versus two copies.
3. PersonaCompiler.compile: tie-break equal trait weights by a stable trait identifier rather than caller input order, avoiding unexpected presentation changes between logically equivalent snapshots; reverse a synthetic equal-weight list.
4. PersonaCompiler.compile: preserve the origin IDs referenced by selected identity and truth anchors in source_items even when the generic source list is capped, maintaining traceability; exercise a harmless selected record beyond the twentieth input.
5. PersonaCompiler.compile: expose truncation counts and budget-used semantics separately from the supplied token budget hint, avoiding a claim that the fixed item caps prove an actual token limit; use synthetic short and long labels.
6. generate_json_schemas.py main: parameterize the schema output directory so validation can generate ephemeral artifacts in a disposable directory without altering the checked-in collection; fixture compares expected filenames.
7. generate_json_schemas.py main: stage the model schema set and validate every generated JSON object before publication, reducing mixed-generation output on ordinary serialization failure; simulate a failure on the second model.
8. generate_json_schemas.py main: add a check-only comparison mode that returns an informative nonzero status on generated-versus-stored drift; use two synthetic schema fixtures differing by one field.
9. generate_json_schemas.py MODELS: derive a manifest listing model names and filenames, then test correspondence with the emitted set so a newly registered model is not silently omitted; verify against harmless empty/small fixtures.

## 2026-12-26

Default branch `development` at [`53809a466f9c`](https://github.com/hrabanazviking/Viking_Girlfriend_Skill_for_OpenClaw/tree/53809a466f9c50b5852a696dd1df5436335bd5b5); active.

1. _get_seasonal_state: compute nearest solstice using previous and following calendar years as candidates so dates just after New Year do not look months from a recent solstice; test December 31 and January 1.
2. _get_seasonal_state: reject unknown hemisphere values instead of silently adopting the northern profile; test accepted enum values and an invalid spelling.
3. SchedulerService.time_of_day: use the configured timezone with one injectable observation instant rather than always host-local hour, keeping declared scheduling context consistent; test two timezones at the same UTC instant.
4. SchedulerService.get_state: distinguish registered jobs from confirmed scheduled jobs when an optional scheduling backend is unavailable; inject a missing backend with two configured jobs and verify counts and degraded status.
5. SchedulerService.register_job: validate a finite positive interval before retaining a job declaration, so malformed jobs never appear registered; test zero, infinity and a valid fractional interval.
6. SchedulerService.register_cron_job: check integer hour/minute ranges before updating the job map, preventing impossible daily times from being retained; cover boundaries and Boolean values.
7. SchedulerService.register_job/register_cron_job: ensure a backend scheduling rejection preserves the previous registration instead of publishing a failed replacement; test a fake scheduler that refuses a replacement.
8. SchedulerService.remove_job: distinguish confirmed backend removal from backend failure before discarding the local registration, retaining a retryable status; exercise a synthetic remove error followed by success.
9. get_heartbeat_age_s: explicitly distinguish a future-dated heartbeat from a current one, so clock skew cannot become negative healthy age; compare present, future and invalid timestamp fixtures.
10. SchedulerService.start: clear degraded state only after a confirmed scheduler start and retain it for failed retries; use a stub succeeding after an initial failure.

## 2026-12-27

Default branch `development` at [`53809a466f9c`](https://github.com/hrabanazviking/Viking_Girlfriend_Skill_for_OpenClaw/tree/53809a466f9c50b5852a696dd1df5436335bd5b5); active.

1. StateBus.__init__: reject zero or negative primary queue size before creating asyncio queues, because such values mean unbounded queues rather than the documented bounded bus; check invalid and positive capacities.
2. StateBus.publish_inbound/publish_state: deliver an independently owned event payload to each consumer or freeze the envelope, so formatting by one subscriber cannot change another subscriber's pending record; use two local observers with a nested fabricated payload.
3. StateBus.publish_inbound/publish_state: disallow reserved wildcard as a concrete event route or deduplicate the matching wildcard queue, preventing one subscriber from receiving the same synthetic event twice; compare normal and wildcard-labeled fixtures.
4. StateBus.subscribe_inbound/subscribe_state: remove empty topic keys on subscriber exit without recreating them through defaultdict indexing, so many one-shot topics leave no obsolete registry rows; check repeated subscribe/close on fabricated topics.
5. StateBus.close: wake blocked subscription iterators using a close sentinel or equivalent explicit lifecycle signal, rather than only clearing the registry; verify an idle local subscriber finishes within a bounded fake event-loop test.
6. StateBus.publish_outbound: return a typed enqueue outcome distinguishing delivery accepted from full queue, letting a caller reconcile its own message state instead of inferring acceptance from a None return; fill a tiny synthetic queue.
7. StateBus.publish_dead_letter/dead_letter_snapshot: define a bounded retained-history policy separate from the pending queue, with explicit eviction counts and a consumer acknowledgement path; use a tiny capacity and synthetic acknowledged events.
8. StateBus.clear_stop/stop_event: preserve an explicit session generation so old waiters cannot be silently disconnected from later stop requests after clearing the entry; test two holders across a synthetic session reset.
9. StateBus.publish_inbound: count rejected nowait publications separately from subscriber fanout losses, reconciling attempted producer work with the existing backpressure counters; fill a fake primary queue and compare subscriber metrics.
10. StateBus.stats: include configured queue capacity and available slots alongside size, so an operator can interpret the same depth on differently configured buses; compare two toy buses with equal item counts and different capacities.

## 2026-12-28

Default branch `development` at [`b73f0cd92498`](https://github.com/hrabanazviking/Viking_Girlfriend_Skill_for_OpenClaw/tree/b73f0cd92498f5cd6bc85a0b76eba820308a0d58); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: viking_girlfriend_skill/scripts/huginn.py, source-backed retrieval and telemetry only, prior proposals.

1. viking_girlfriend_skill/scripts/huginn.py _detect_domain: deduplicate repeated vocabulary entries and define overlap accounting for long phrases versus their individual tokens, preserving confidence range; use toy repeated and overlapping tokens.
2. viking_girlfriend_skill/scripts/huginn.py _detect_domain: match multiword terms against token boundaries rather than arbitrary substrings so innocuous longer words do not count as matches; test synthetic near-match and exact phrase.
3. viking_girlfriend_skill/scripts/huginn.py _detect_domain: explicitly define deterministic tie behavior and represent ambiguous domains as ambiguous or global fallback rather than insertion order; compare equal-score fabricated vocabularies.
4. viking_girlfriend_skill/scripts/huginn.py RetrievalRequest: validate positive initial/final bounds and final <= initial; test invalid limits and normal bounded fixture before dependency invocation.
5. viking_girlfriend_skill/scripts/huginn.py RetrievalResult.to_dict: replace default query preview with non-content correlation ID and length, with opt-in diagnostic view; test fabricated query containing a sentinel confidential string and confirm no content in default telemetry.
6. viking_girlfriend_skill/scripts/huginn.py HuginnRetriever.__init__: bound retrieval timing history or use online aggregate with explicit sample coverage for long-running operation; exercise synthetic sequence beyond retention cap.

Limitations: No companion dialogue or personal content reviewed; no model calls.

## 2026-12-29

Default branch `development` at [`fe36cbef0281`](https://github.com/hrabanazviking/Viking_Girlfriend_Skill_for_OpenClaw/tree/fe36cbef0281c09dae0562d42dd9fa8263acaac1); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Code: config_loader.py, crash_reporting.py, state_bus.py; cumulative proposal ledger; state_bus.py lifecycle and stop-signals.

1. viking_girlfriend_skill/scripts/config_loader.py ConfigLoader.load: return detached or immutable cached data to prevent a consumer mutating later reads. Edit a nested synthetic JSON result and verify second read.
2. viking_girlfriend_skill/scripts/config_loader.py ConfigLoader._load_csv: detect missing/extra columns before claiming complete success; return structured row number diagnostics for ragged synthetic CSVs.
3. viking_girlfriend_skill/scripts/crash_reporting.py CrashReporter.report_exception: use collision-resistant event identity across reporter instances/restarts rather than only timestamp plus in-memory counter; simulate two reporters with same frozen clock.
4. viking_girlfriend_skill/scripts/crash_reporting.py CrashReporter._safe_write_json: distinguish backup-only persistence from primary success and clean orphan staging files after failed replace; use mock write fault and verify receipt/location correctness.
5. viking_girlfriend_skill/scripts/crash_reporting.py _safe_serialize: use bounded iteration for long sequences instead of eagerly copying entire list/tuple/set before slicing; compare retained entries, dropped count and peak memory on fabricated large container.
6. viking_girlfriend_skill/scripts/state_bus.py StateBus.__init__: require positive integer queue capacity so asyncio maxsize=0 cannot accidentally make a queue unbounded; test invalid and tiny valid limits.
7. viking_girlfriend_skill/scripts/crash_reporting.py CrashReporter._append_index: coordinate read-modify-write under shared ownership so two concurrent reports cannot lose an index entry. Barrier-inject two fabricated crashes and verify both event IDs remain indexed.
8. viking_girlfriend_skill/scripts/crash_reporting.py CrashReporter._write_summary_report: label total recorded crashes as retained index count and separately report lifetime coverage, because the index truncates to 500. Compare a 501-event synthetic retained set.
9. viking_girlfriend_skill/scripts/crash_reporting.py CrashReporter._load_json_recovering: distinguish valid JSON of wrong schema from valid expected container and use collision-free quarantine names rather than fixed .corrupt path, preserving prior evidence. Test two malformed toy reports in sequence.
10. viking_girlfriend_skill/scripts/crash_reporting.py CrashReporter.capture_runtime_snapshot: default to redacted argv schema (argument names and count, not content) with explicit opt-in diagnostics to avoid accidental disclosure in crash artifacts. Test fabricated confidential CLI argument and confirm default snapshot omits value.

Limitations: Static code only; no private dialogue, personal contents or runtime state inspected.


## 2026-12-30

Default branch `development` at [`fd6493174f85`](https://github.com/hrabanazviking/Viking_Girlfriend_Skill_for_OpenClaw/tree/fd6493174f850bc720bec1fb68405b6257f1f1a5); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Static source review: viking_girlfriend_skill/scripts/metabolism.py, viking_girlfriend_skill/scripts/environment_mapper.py; cumulative SAGA_IDEAS.md including Dec 29.

1. **viking_girlfriend_skill/scripts/metabolism.py MetabolismAdapter._read_cpu** — Separate unavailable measurement from measured zero instead of fallback 0.0.
   - Payoff: Avoid falsely calm somatic state.
   - Check: Mock psutil failure versus true idle.
2. **viking_girlfriend_skill/scripts/metabolism.py MetabolismAdapter._read_ram** — Propagate measurement status into state/prompt; avoid treating failed sample as zero RAM use.
   - Payoff: Honest memory pressure reporting.
   - Check: Mock missing RAM metric with other metrics available.
3. **viking_girlfriend_skill/scripts/metabolism.py MetabolismAdapter._poll** — Take disk/net baseline from same sample used for computed rate, avoiding second counter read.
   - Payoff: Accurate throughput for short intervals.
   - Check: Fake successive counter values with distinct timestamps.
4. **viking_girlfriend_skill/scripts/metabolism.py MetabolismAdapter._read_disk_rate** — Label reset/wrapped counters as new baseline rather than genuine zero traffic.
   - Payoff: Distinguish quiet from unavailable intervals.
   - Check: Fake counter decreases and subsequent increase.
5. **viking_girlfriend_skill/scripts/metabolism.py MetabolismAdapter._read_cpu** — Use a dedicated periodic nonblocking sampler with explicit first-sample status instead of one-second blocking poll on request.
   - Payoff: Lower request latency without inventing measurements.
   - Check: Mock periodic samples and verify first sample unavailable, subsequent state correct.
6. **viking_girlfriend_skill/scripts/metabolism.py MetabolismAdapter._energy_reserve_label** — Distinguish unavailable battery probe from known desktop without battery.
   - Payoff: Avoid claiming full energy for unknown state.
   - Check: Fake desktop, battery read error and charging battery.
7. **viking_girlfriend_skill/scripts/environment_mapper.py ObjectState.is_expired** — Flag malformed expiry as invalid instead of unlimited lifetime.
   - Payoff: Prevents stale state persisting unknowingly.
   - Check: Fixture with malformed date and no expiry.
8. **viking_girlfriend_skill/scripts/environment_mapper.py EnvironmentMapper._save_object_states** — Use atomic temporary-file publication and report persistence failure separately from in-memory update.
   - Payoff: Avoid truncated state on interruption.
   - Check: Inject failed write/replace in disposable state file.
9. **viking_girlfriend_skill/scripts/environment_mapper.py EnvironmentMapper._resolve** — Reject nonmapping area/room data and malformed path components with explicit unavailable status.
   - Payoff: Avoid mapping-method errors and ambiguous locations.
   - Check: Fabricated JSON with list area, extra segment, valid room.
10. **viking_girlfriend_skill/scripts/environment_mapper.py EnvironmentMapper.set_object_state** — Use tuple key or unambiguous encoded composite ID rather than colon concatenation.
   - Payoff: Separate object and room identity.
   - Check: Two synthetic pairs whose colon joins collide.

Coverage note: Sampled source only; proposals untested, no code executed.



## 2026-12-31

Default branch `development` at [`d18166833a2f`](https://github.com/hrabanazviking/Viking_Girlfriend_Skill_for_OpenClaw/tree/d18166833a2f90c393f66521e691f011b3112969); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **viking_girlfriend_skill/scripts/state_bus.py publish_outbound** — Return explicit enqueued versus full outcome while preserving drop metrics.
   - Payoff: Caller knows whether response entered delivery queue.
   - Check: Fill capacity one and verify result for second event.
2. **viking_girlfriend_skill/scripts/state_bus.py publish_dead_letter** — Bound historical dead-letter snapshots independently of pending queue and retain count of expired records.
   - Payoff: Prevent indefinite history growth.
   - Check: Append drained synthetic failures beyond retention.
3. **viking_girlfriend_skill/scripts/state_bus.py dead_letter_snapshot** — Detach returned event metadata from stored history.
   - Payoff: Caller cannot silently mutate recorded failure metadata.
   - Check: Modify nested metadata in snapshot then reread.
4. **viking_girlfriend_skill/scripts/state_bus.py subscribe_inbound** — Remove empty topic keys when the last subscriber exits.
   - Payoff: Avoid accumulating empty dynamic topic names.
   - Check: Subscribe and cancel many unique synthetic channels.
5. **viking_girlfriend_skill/scripts/state_bus.py subscribe_state** — Mirror empty topic-key cleanup for state subscribers.
   - Payoff: Consistent telemetry and lifecycle cleanup.
   - Check: Close last wildcard and named subscriptions.
6. **viking_girlfriend_skill/scripts/state_bus.py publish_state** — Define wildcard as subscription selector only and enforce ordinary event-type vocabulary at publication.
   - Payoff: Prevent ambiguous fanout classification.
   - Check: Named event delivered once to wildcard subscriber.
7. **viking_girlfriend_skill/scripts/state_bus.py publish_inbound** — Track rejected immediate inbound publication count separately from slow-subscriber drops.
   - Payoff: Distinguish admission backpressure from fanout loss.
   - Check: Fill main queue while subscriber stays idle.
8. **viking_girlfriend_skill/scripts/state_bus.py close** — Wake blocked subscriptions with explicit terminal notification instead of only clearing registrations.
   - Payoff: Awaiting iterators can terminate predictably.
   - Check: Start waiting synthetic subscription, close, verify task exits.
9. **viking_girlfriend_skill/scripts/state_bus.py stats** — Expose oldest pending outbound age using monotonic enqueue time, not just supplied event timestamp.
   - Payoff: Measure actual queue latency accurately.
   - Check: Fake clock and out-of-order created_at strings.
10. **viking_girlfriend_skill/scripts/state_bus.py publish_state** — Offer immutable event payload snapshot at publish boundary, with documented ownership.
   - Payoff: Subscriber changes cannot mutate another subscriber's view.
   - Check: Two synthetic subscribers mutate one nested payload.

Coverage note: 10 qualifying public proposals; bounded sample, no code changes or tests executed.


## 2027-01-01

Default branch `development` at [`e9cc1d3aa9c1`](https://github.com/hrabanazviking/Viking_Girlfriend_Skill_for_OpenClaw/tree/e9cc1d3aa9c103796e7d29e00de63474422910d1); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **viking_girlfriend_skill/scripts/environment_mapper.py EnvironmentMapper.get_state** — Distinguish imagined context: Add explicit declared-map provenance and distinguish generated ambiance from sensor observation.
   - Payoff: Prevents fictional room descriptions being treated as measured reality.
   - Check: Synthetic map and missing location produce provenance status..
2. **viking_girlfriend_skill/scripts/environment_mapper.py EnvironmentMapper.get_state** — Validate activity collection: Require string-list activity data rather than splitting malformed strings into characters.
   - Payoff: Produces coherent activity prompts.
   - Check: Fixtures string, mapping, list with numbers and valid list..
3. **viking_girlfriend_skill/scripts/environment_mapper.py EnvironmentMapper.get_state** — Time-of-day override status: Report scheduler unavailable separately from missing configured override.
   - Payoff: Makes base vibe fallback interpretable.
   - Check: Mock absent scheduler versus valid time with no override..
4. **viking_girlfriend_skill/scripts/environment_mapper.py EnvironmentMapper.get_state** — Location-scoped object view: Use full resolved area/place identity for active object presentation, migrating existing room IDs only when unambiguous.
   - Payoff: Avoids mixing similar rooms across areas.
   - Check: Fixture two areas with same room basename..
5. **viking_girlfriend_skill/scripts/environment_mapper.py EnvironmentMapper.list_locations** — Resolve-list parity: Require every enumerated location to resolve to a mapping with accepted room schema.
   - Payoff: Prevents chooser entries that cannot form useful context.
   - Check: Mixed valid and invalid area fixture..
6. **viking_girlfriend_skill/scripts/environment_mapper.py EnvironmentMapper.get_sensory_hints** — Inject session random source: Allow seed or RNG injection for reproducible sensory tests, leaving random default.
   - Payoff: Makes stochastic UI tests stable.
   - Check: Two same-seed instances produce same sequence..
7. **viking_girlfriend_skill/scripts/environment_mapper.py EnvironmentMapper.get_sensory_hints** — Sensory channel validation: Filter channels by declared channel vocabulary and nonempty string values before selection.
   - Payoff: Avoids incoherent sensory strings.
   - Check: Fixtures unknown key, empty string and valid sound..
8. **viking_girlfriend_skill/scripts/environment_mapper.py EnvironmentMapper._load_object_states** — Two-phase object import: Validate persisted records into a temporary dictionary before publishing state; explicitly report invalid rows.
   - Payoff: Avoids partially loaded state appearing complete after one malformed entry.
   - Check: Mixed good and malformed records, verify no silent partial publication..
9. **viking_girlfriend_skill/scripts/environment_mapper.py EnvironmentMapper._load_object_states** — Versioned object state envelope: Version serialized state format and define migration receipt for older unversioned format.
   - Payoff: Allows data evolution without silently reinterpreting IDs.
   - Check: Round-trip old and new synthetic envelopes..
10. **viking_girlfriend_skill/scripts/environment_mapper.py EnvironmentState.to_dict** — Independent snapshot lists: Copy activities and object_states into returned mapping so consumer edits cannot alter captured state.
   - Payoff: Preserves snapshot ownership.
   - Check: Mutate returned lists and compare original state..

Coverage note: 10 qualifying public proposals; bounded sample, no code changes or tests executed.
