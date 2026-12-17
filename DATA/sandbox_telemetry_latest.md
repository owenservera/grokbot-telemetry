# sandbox_telemetry_parse — 2026-12-17 18:12:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4997132 lines=10849
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4872 |
| `process_role_sample` | 4872 |
| `store_fuse_start` | 1095 |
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
| `chromeBrowserPssKb` | {'int': 4872} |
| `chromeGpuPssKb` | {'int': 4872} |
| `chromeOtherPssKb` | {'int': 4872} |
| `chromeProcesses` | {'int': 4872} |
| `chromeProfiles` | {'int': 4872} |
| `chromeRendererMaxPssKb` | {'int': 4872} |
| `chromeRendererPssKb` | {'int': 4872} |
| `chromeRenderers` | {'int': 4872} |
| `chromeTabs` | {'int': 4872} |
| `chromeTabsProbedProfiles` | {'int': 4872} |
| `chromeUtilityPssKb` | {'int': 4872} |
| `desktopPssKb` | {'int': 4872} |
| `hostPssKb` | {'int': 4872} |
| `kind` | {'str': 4872} |
| `memAvailableKb` | {'int': 4872} |
| `memTotalKb` | {'int': 4872} |
| `otherPssKb` | {'int': 4872} |
| `processes` | {'int': 4872} |
| `pssFallbackProcesses` | {'int': 4872} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4872} |
| `boundedLogPssKb` | {'int': 4872} |
| `boxNodeOtherPssKb` | {'int': 4872} |
| `cookiePersistPssKb` | {'int': 4872} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4872} |
| `execDaemonWindowProcesses` | {'int': 4872} |
| `execDaemonWindowPssKb` | {'int': 4872} |
| `kind` | {'str': 4872} |
| `playwrightServerPssKb` | {'int': 4872} |
| `playwrightWorkerPssKb` | {'int': 4872} |
| `sandHostPssKb` | {'int': 4872} |
| `sessionSyncPssKb` | {'int': 4872} |
| `supervisorPssKb` | {'int': 4872} |
| `uaGovernorPssKb` | {'int': 4872} |
| `unrecognizedNodeProcesses` | {'int': 4872} |
| `unrecognizedNodePssKb` | {'int': 4872} |
| `webBotAuthPssKb` | {'int': 4872} |
| `windowRouterPssKb` | {'int': 4872} |
| `xfcePanelPssKb` | {'int': 4872} |
| `xvfbPssKb` | {'int': 4872} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1095} |
| `kind` | {'str': 1095} |
| `source` | {'str': 1095} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4872 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
