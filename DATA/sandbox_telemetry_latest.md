# sandbox_telemetry_parse — 2026-12-16 22:05:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4066652 lines=8857
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3965 |
| `process_role_sample` | 3965 |
| `store_fuse_start` | 917 |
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
| `chromeBrowserPssKb` | {'int': 3965} |
| `chromeGpuPssKb` | {'int': 3965} |
| `chromeOtherPssKb` | {'int': 3965} |
| `chromeProcesses` | {'int': 3965} |
| `chromeProfiles` | {'int': 3965} |
| `chromeRendererMaxPssKb` | {'int': 3965} |
| `chromeRendererPssKb` | {'int': 3965} |
| `chromeRenderers` | {'int': 3965} |
| `chromeTabs` | {'int': 3965} |
| `chromeTabsProbedProfiles` | {'int': 3965} |
| `chromeUtilityPssKb` | {'int': 3965} |
| `desktopPssKb` | {'int': 3965} |
| `hostPssKb` | {'int': 3965} |
| `kind` | {'str': 3965} |
| `memAvailableKb` | {'int': 3965} |
| `memTotalKb` | {'int': 3965} |
| `otherPssKb` | {'int': 3965} |
| `processes` | {'int': 3965} |
| `pssFallbackProcesses` | {'int': 3965} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3965} |
| `boundedLogPssKb` | {'int': 3965} |
| `boxNodeOtherPssKb` | {'int': 3965} |
| `cookiePersistPssKb` | {'int': 3965} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3965} |
| `execDaemonWindowProcesses` | {'int': 3965} |
| `execDaemonWindowPssKb` | {'int': 3965} |
| `kind` | {'str': 3965} |
| `playwrightServerPssKb` | {'int': 3965} |
| `playwrightWorkerPssKb` | {'int': 3965} |
| `sandHostPssKb` | {'int': 3965} |
| `sessionSyncPssKb` | {'int': 3965} |
| `supervisorPssKb` | {'int': 3965} |
| `uaGovernorPssKb` | {'int': 3965} |
| `unrecognizedNodeProcesses` | {'int': 3965} |
| `unrecognizedNodePssKb` | {'int': 3965} |
| `webBotAuthPssKb` | {'int': 3965} |
| `windowRouterPssKb` | {'int': 3965} |
| `xfcePanelPssKb` | {'int': 3965} |
| `xvfbPssKb` | {'int': 3965} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 917} |
| `kind` | {'str': 917} |
| `source` | {'str': 917} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3965 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
