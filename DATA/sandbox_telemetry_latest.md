# sandbox_telemetry_parse — 2026-12-18 15:09:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5898807 lines=12797
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5753 |
| `process_role_sample` | 5753 |
| `store_fuse_start` | 1281 |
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
| `chromeBrowserPssKb` | {'int': 5753} |
| `chromeGpuPssKb` | {'int': 5753} |
| `chromeOtherPssKb` | {'int': 5753} |
| `chromeProcesses` | {'int': 5753} |
| `chromeProfiles` | {'int': 5753} |
| `chromeRendererMaxPssKb` | {'int': 5753} |
| `chromeRendererPssKb` | {'int': 5753} |
| `chromeRenderers` | {'int': 5753} |
| `chromeTabs` | {'int': 5753} |
| `chromeTabsProbedProfiles` | {'int': 5753} |
| `chromeUtilityPssKb` | {'int': 5753} |
| `desktopPssKb` | {'int': 5753} |
| `hostPssKb` | {'int': 5753} |
| `kind` | {'str': 5753} |
| `memAvailableKb` | {'int': 5753} |
| `memTotalKb` | {'int': 5753} |
| `otherPssKb` | {'int': 5753} |
| `processes` | {'int': 5753} |
| `pssFallbackProcesses` | {'int': 5753} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5753} |
| `boundedLogPssKb` | {'int': 5753} |
| `boxNodeOtherPssKb` | {'int': 5753} |
| `cookiePersistPssKb` | {'int': 5753} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5753} |
| `execDaemonWindowProcesses` | {'int': 5753} |
| `execDaemonWindowPssKb` | {'int': 5753} |
| `kind` | {'str': 5753} |
| `playwrightServerPssKb` | {'int': 5753} |
| `playwrightWorkerPssKb` | {'int': 5753} |
| `sandHostPssKb` | {'int': 5753} |
| `sessionSyncPssKb` | {'int': 5753} |
| `supervisorPssKb` | {'int': 5753} |
| `uaGovernorPssKb` | {'int': 5753} |
| `unrecognizedNodeProcesses` | {'int': 5753} |
| `unrecognizedNodePssKb` | {'int': 5753} |
| `webBotAuthPssKb` | {'int': 5753} |
| `windowRouterPssKb` | {'int': 5753} |
| `xfcePanelPssKb` | {'int': 5753} |
| `xvfbPssKb` | {'int': 5753} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1281} |
| `kind` | {'str': 1281} |
| `source` | {'str': 1281} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5753 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
