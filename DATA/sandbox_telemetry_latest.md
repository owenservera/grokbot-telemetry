# sandbox_telemetry_parse — 2026-12-22 18:26:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7797216 lines=16914
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7607 |
| `process_role_sample` | 7607 |
| `store_fuse_start` | 1688 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 7607} |
| `chromeGpuPssKb` | {'int': 7607} |
| `chromeOtherPssKb` | {'int': 7607} |
| `chromeProcesses` | {'int': 7607} |
| `chromeProfiles` | {'int': 7607} |
| `chromeRendererMaxPssKb` | {'int': 7607} |
| `chromeRendererPssKb` | {'int': 7607} |
| `chromeRenderers` | {'int': 7607} |
| `chromeTabs` | {'int': 7607} |
| `chromeTabsProbedProfiles` | {'int': 7607} |
| `chromeUtilityPssKb` | {'int': 7607} |
| `desktopPssKb` | {'int': 7607} |
| `hostPssKb` | {'int': 7607} |
| `kind` | {'str': 7607} |
| `memAvailableKb` | {'int': 7607} |
| `memTotalKb` | {'int': 7607} |
| `otherPssKb` | {'int': 7607} |
| `processes` | {'int': 7607} |
| `pssFallbackProcesses` | {'int': 7607} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7607} |
| `boundedLogPssKb` | {'int': 7607} |
| `boxNodeOtherPssKb` | {'int': 7607} |
| `cookiePersistPssKb` | {'int': 7607} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7607} |
| `execDaemonWindowProcesses` | {'int': 7607} |
| `execDaemonWindowPssKb` | {'int': 7607} |
| `kind` | {'str': 7607} |
| `playwrightServerPssKb` | {'int': 7607} |
| `playwrightWorkerPssKb` | {'int': 7607} |
| `sandHostPssKb` | {'int': 7607} |
| `sessionSyncPssKb` | {'int': 7607} |
| `supervisorPssKb` | {'int': 7607} |
| `uaGovernorPssKb` | {'int': 7607} |
| `unrecognizedNodeProcesses` | {'int': 7607} |
| `unrecognizedNodePssKb` | {'int': 7607} |
| `webBotAuthPssKb` | {'int': 7607} |
| `windowRouterPssKb` | {'int': 7607} |
| `xfcePanelPssKb` | {'int': 7607} |
| `xvfbPssKb` | {'int': 7607} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1688} |
| `kind` | {'str': 1688} |
| `source` | {'str': 1688} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7607 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
