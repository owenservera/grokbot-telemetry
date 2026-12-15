# sandbox_telemetry_parse — 2026-12-15 06:51:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2344490 lines=5148
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2288 |
| `process_role_sample` | 2288 |
| `store_fuse_start` | 564 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2288} |
| `chromeGpuPssKb` | {'int': 2288} |
| `chromeOtherPssKb` | {'int': 2288} |
| `chromeProcesses` | {'int': 2288} |
| `chromeProfiles` | {'int': 2288} |
| `chromeRendererMaxPssKb` | {'int': 2288} |
| `chromeRendererPssKb` | {'int': 2288} |
| `chromeRenderers` | {'int': 2288} |
| `chromeTabs` | {'int': 2288} |
| `chromeTabsProbedProfiles` | {'int': 2288} |
| `chromeUtilityPssKb` | {'int': 2288} |
| `desktopPssKb` | {'int': 2288} |
| `hostPssKb` | {'int': 2288} |
| `kind` | {'str': 2288} |
| `memAvailableKb` | {'int': 2288} |
| `memTotalKb` | {'int': 2288} |
| `otherPssKb` | {'int': 2288} |
| `processes` | {'int': 2288} |
| `pssFallbackProcesses` | {'int': 2288} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2288} |
| `boundedLogPssKb` | {'int': 2288} |
| `boxNodeOtherPssKb` | {'int': 2288} |
| `cookiePersistPssKb` | {'int': 2288} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2288} |
| `execDaemonWindowProcesses` | {'int': 2288} |
| `execDaemonWindowPssKb` | {'int': 2288} |
| `kind` | {'str': 2288} |
| `playwrightServerPssKb` | {'int': 2288} |
| `playwrightWorkerPssKb` | {'int': 2288} |
| `sandHostPssKb` | {'int': 2288} |
| `sessionSyncPssKb` | {'int': 2288} |
| `supervisorPssKb` | {'int': 2288} |
| `uaGovernorPssKb` | {'int': 2288} |
| `unrecognizedNodeProcesses` | {'int': 2288} |
| `unrecognizedNodePssKb` | {'int': 2288} |
| `webBotAuthPssKb` | {'int': 2288} |
| `windowRouterPssKb` | {'int': 2288} |
| `xfcePanelPssKb` | {'int': 2288} |
| `xvfbPssKb` | {'int': 2288} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 564} |
| `kind` | {'str': 564} |
| `source` | {'str': 564} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2288 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
