# sandbox_telemetry_parse — 2026-12-22 00:10:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7054674 lines=15295
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6884 |
| `process_role_sample` | 6884 |
| `store_fuse_start` | 1515 |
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
| `chromeBrowserPssKb` | {'int': 6884} |
| `chromeGpuPssKb` | {'int': 6884} |
| `chromeOtherPssKb` | {'int': 6884} |
| `chromeProcesses` | {'int': 6884} |
| `chromeProfiles` | {'int': 6884} |
| `chromeRendererMaxPssKb` | {'int': 6884} |
| `chromeRendererPssKb` | {'int': 6884} |
| `chromeRenderers` | {'int': 6884} |
| `chromeTabs` | {'int': 6884} |
| `chromeTabsProbedProfiles` | {'int': 6884} |
| `chromeUtilityPssKb` | {'int': 6884} |
| `desktopPssKb` | {'int': 6884} |
| `hostPssKb` | {'int': 6884} |
| `kind` | {'str': 6884} |
| `memAvailableKb` | {'int': 6884} |
| `memTotalKb` | {'int': 6884} |
| `otherPssKb` | {'int': 6884} |
| `processes` | {'int': 6884} |
| `pssFallbackProcesses` | {'int': 6884} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6884} |
| `boundedLogPssKb` | {'int': 6884} |
| `boxNodeOtherPssKb` | {'int': 6884} |
| `cookiePersistPssKb` | {'int': 6884} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6884} |
| `execDaemonWindowProcesses` | {'int': 6884} |
| `execDaemonWindowPssKb` | {'int': 6884} |
| `kind` | {'str': 6884} |
| `playwrightServerPssKb` | {'int': 6884} |
| `playwrightWorkerPssKb` | {'int': 6884} |
| `sandHostPssKb` | {'int': 6884} |
| `sessionSyncPssKb` | {'int': 6884} |
| `supervisorPssKb` | {'int': 6884} |
| `uaGovernorPssKb` | {'int': 6884} |
| `unrecognizedNodeProcesses` | {'int': 6884} |
| `unrecognizedNodePssKb` | {'int': 6884} |
| `webBotAuthPssKb` | {'int': 6884} |
| `windowRouterPssKb` | {'int': 6884} |
| `xfcePanelPssKb` | {'int': 6884} |
| `xvfbPssKb` | {'int': 6884} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1515} |
| `kind` | {'str': 1515} |
| `source` | {'str': 1515} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6884 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
