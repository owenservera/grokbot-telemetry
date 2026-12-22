# sandbox_telemetry_parse — 2026-12-22 23:22:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7987122 lines=17333
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7791 |
| `process_role_sample` | 7791 |
| `store_fuse_start` | 1739 |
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
| `chromeBrowserPssKb` | {'int': 7791} |
| `chromeGpuPssKb` | {'int': 7791} |
| `chromeOtherPssKb` | {'int': 7791} |
| `chromeProcesses` | {'int': 7791} |
| `chromeProfiles` | {'int': 7791} |
| `chromeRendererMaxPssKb` | {'int': 7791} |
| `chromeRendererPssKb` | {'int': 7791} |
| `chromeRenderers` | {'int': 7791} |
| `chromeTabs` | {'int': 7791} |
| `chromeTabsProbedProfiles` | {'int': 7791} |
| `chromeUtilityPssKb` | {'int': 7791} |
| `desktopPssKb` | {'int': 7791} |
| `hostPssKb` | {'int': 7791} |
| `kind` | {'str': 7791} |
| `memAvailableKb` | {'int': 7791} |
| `memTotalKb` | {'int': 7791} |
| `otherPssKb` | {'int': 7791} |
| `processes` | {'int': 7791} |
| `pssFallbackProcesses` | {'int': 7791} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7791} |
| `boundedLogPssKb` | {'int': 7791} |
| `boxNodeOtherPssKb` | {'int': 7791} |
| `cookiePersistPssKb` | {'int': 7791} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7791} |
| `execDaemonWindowProcesses` | {'int': 7791} |
| `execDaemonWindowPssKb` | {'int': 7791} |
| `kind` | {'str': 7791} |
| `playwrightServerPssKb` | {'int': 7791} |
| `playwrightWorkerPssKb` | {'int': 7791} |
| `sandHostPssKb` | {'int': 7791} |
| `sessionSyncPssKb` | {'int': 7791} |
| `supervisorPssKb` | {'int': 7791} |
| `uaGovernorPssKb` | {'int': 7791} |
| `unrecognizedNodeProcesses` | {'int': 7791} |
| `unrecognizedNodePssKb` | {'int': 7791} |
| `webBotAuthPssKb` | {'int': 7791} |
| `windowRouterPssKb` | {'int': 7791} |
| `xfcePanelPssKb` | {'int': 7791} |
| `xvfbPssKb` | {'int': 7791} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1739} |
| `kind` | {'str': 1739} |
| `source` | {'str': 1739} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7791 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
