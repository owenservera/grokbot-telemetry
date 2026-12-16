# sandbox_telemetry_parse — 2026-12-16 20:49:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4007962 lines=8729
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3908 |
| `process_role_sample` | 3908 |
| `store_fuse_start` | 903 |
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
| `chromeBrowserPssKb` | {'int': 3908} |
| `chromeGpuPssKb` | {'int': 3908} |
| `chromeOtherPssKb` | {'int': 3908} |
| `chromeProcesses` | {'int': 3908} |
| `chromeProfiles` | {'int': 3908} |
| `chromeRendererMaxPssKb` | {'int': 3908} |
| `chromeRendererPssKb` | {'int': 3908} |
| `chromeRenderers` | {'int': 3908} |
| `chromeTabs` | {'int': 3908} |
| `chromeTabsProbedProfiles` | {'int': 3908} |
| `chromeUtilityPssKb` | {'int': 3908} |
| `desktopPssKb` | {'int': 3908} |
| `hostPssKb` | {'int': 3908} |
| `kind` | {'str': 3908} |
| `memAvailableKb` | {'int': 3908} |
| `memTotalKb` | {'int': 3908} |
| `otherPssKb` | {'int': 3908} |
| `processes` | {'int': 3908} |
| `pssFallbackProcesses` | {'int': 3908} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3908} |
| `boundedLogPssKb` | {'int': 3908} |
| `boxNodeOtherPssKb` | {'int': 3908} |
| `cookiePersistPssKb` | {'int': 3908} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3908} |
| `execDaemonWindowProcesses` | {'int': 3908} |
| `execDaemonWindowPssKb` | {'int': 3908} |
| `kind` | {'str': 3908} |
| `playwrightServerPssKb` | {'int': 3908} |
| `playwrightWorkerPssKb` | {'int': 3908} |
| `sandHostPssKb` | {'int': 3908} |
| `sessionSyncPssKb` | {'int': 3908} |
| `supervisorPssKb` | {'int': 3908} |
| `uaGovernorPssKb` | {'int': 3908} |
| `unrecognizedNodeProcesses` | {'int': 3908} |
| `unrecognizedNodePssKb` | {'int': 3908} |
| `webBotAuthPssKb` | {'int': 3908} |
| `windowRouterPssKb` | {'int': 3908} |
| `xfcePanelPssKb` | {'int': 3908} |
| `xvfbPssKb` | {'int': 3908} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 903} |
| `kind` | {'str': 903} |
| `source` | {'str': 903} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3908 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
