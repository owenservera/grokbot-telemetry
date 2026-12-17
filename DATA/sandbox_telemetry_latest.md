# sandbox_telemetry_parse — 2026-12-17 13:22:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4783359 lines=10387
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4664 |
| `process_role_sample` | 4664 |
| `store_fuse_start` | 1049 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 4664} |
| `chromeGpuPssKb` | {'int': 4664} |
| `chromeOtherPssKb` | {'int': 4664} |
| `chromeProcesses` | {'int': 4664} |
| `chromeProfiles` | {'int': 4664} |
| `chromeRendererMaxPssKb` | {'int': 4664} |
| `chromeRendererPssKb` | {'int': 4664} |
| `chromeRenderers` | {'int': 4664} |
| `chromeTabs` | {'int': 4664} |
| `chromeTabsProbedProfiles` | {'int': 4664} |
| `chromeUtilityPssKb` | {'int': 4664} |
| `desktopPssKb` | {'int': 4664} |
| `hostPssKb` | {'int': 4664} |
| `kind` | {'str': 4664} |
| `memAvailableKb` | {'int': 4664} |
| `memTotalKb` | {'int': 4664} |
| `otherPssKb` | {'int': 4664} |
| `processes` | {'int': 4664} |
| `pssFallbackProcesses` | {'int': 4664} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4664} |
| `boundedLogPssKb` | {'int': 4664} |
| `boxNodeOtherPssKb` | {'int': 4664} |
| `cookiePersistPssKb` | {'int': 4664} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4664} |
| `execDaemonWindowProcesses` | {'int': 4664} |
| `execDaemonWindowPssKb` | {'int': 4664} |
| `kind` | {'str': 4664} |
| `playwrightServerPssKb` | {'int': 4664} |
| `playwrightWorkerPssKb` | {'int': 4664} |
| `sandHostPssKb` | {'int': 4664} |
| `sessionSyncPssKb` | {'int': 4664} |
| `supervisorPssKb` | {'int': 4664} |
| `uaGovernorPssKb` | {'int': 4664} |
| `unrecognizedNodeProcesses` | {'int': 4664} |
| `unrecognizedNodePssKb` | {'int': 4664} |
| `webBotAuthPssKb` | {'int': 4664} |
| `windowRouterPssKb` | {'int': 4664} |
| `xfcePanelPssKb` | {'int': 4664} |
| `xvfbPssKb` | {'int': 4664} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1049} |
| `kind` | {'str': 1049} |
| `source` | {'str': 1049} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4664 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
