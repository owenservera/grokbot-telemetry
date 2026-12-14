# sandbox_telemetry_parse — 2026-12-14 19:20:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1853863 lines=4089
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1810 |
| `process_role_sample` | 1810 |
| `store_fuse_start` | 461 |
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
| `chromeBrowserPssKb` | {'int': 1810} |
| `chromeGpuPssKb` | {'int': 1810} |
| `chromeOtherPssKb` | {'int': 1810} |
| `chromeProcesses` | {'int': 1810} |
| `chromeProfiles` | {'int': 1810} |
| `chromeRendererMaxPssKb` | {'int': 1810} |
| `chromeRendererPssKb` | {'int': 1810} |
| `chromeRenderers` | {'int': 1810} |
| `chromeTabs` | {'int': 1810} |
| `chromeTabsProbedProfiles` | {'int': 1810} |
| `chromeUtilityPssKb` | {'int': 1810} |
| `desktopPssKb` | {'int': 1810} |
| `hostPssKb` | {'int': 1810} |
| `kind` | {'str': 1810} |
| `memAvailableKb` | {'int': 1810} |
| `memTotalKb` | {'int': 1810} |
| `otherPssKb` | {'int': 1810} |
| `processes` | {'int': 1810} |
| `pssFallbackProcesses` | {'int': 1810} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1810} |
| `boundedLogPssKb` | {'int': 1810} |
| `boxNodeOtherPssKb` | {'int': 1810} |
| `cookiePersistPssKb` | {'int': 1810} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1810} |
| `execDaemonWindowProcesses` | {'int': 1810} |
| `execDaemonWindowPssKb` | {'int': 1810} |
| `kind` | {'str': 1810} |
| `playwrightServerPssKb` | {'int': 1810} |
| `playwrightWorkerPssKb` | {'int': 1810} |
| `sandHostPssKb` | {'int': 1810} |
| `sessionSyncPssKb` | {'int': 1810} |
| `supervisorPssKb` | {'int': 1810} |
| `uaGovernorPssKb` | {'int': 1810} |
| `unrecognizedNodeProcesses` | {'int': 1810} |
| `unrecognizedNodePssKb` | {'int': 1810} |
| `webBotAuthPssKb` | {'int': 1810} |
| `windowRouterPssKb` | {'int': 1810} |
| `xfcePanelPssKb` | {'int': 1810} |
| `xvfbPssKb` | {'int': 1810} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 461} |
| `kind` | {'str': 461} |
| `source` | {'str': 461} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1810 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
