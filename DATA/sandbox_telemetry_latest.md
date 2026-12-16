# sandbox_telemetry_parse — 2026-12-17 00:10:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4162982 lines=9062
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4059 |
| `process_role_sample` | 4059 |
| `store_fuse_start` | 934 |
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
| `chromeBrowserPssKb` | {'int': 4059} |
| `chromeGpuPssKb` | {'int': 4059} |
| `chromeOtherPssKb` | {'int': 4059} |
| `chromeProcesses` | {'int': 4059} |
| `chromeProfiles` | {'int': 4059} |
| `chromeRendererMaxPssKb` | {'int': 4059} |
| `chromeRendererPssKb` | {'int': 4059} |
| `chromeRenderers` | {'int': 4059} |
| `chromeTabs` | {'int': 4059} |
| `chromeTabsProbedProfiles` | {'int': 4059} |
| `chromeUtilityPssKb` | {'int': 4059} |
| `desktopPssKb` | {'int': 4059} |
| `hostPssKb` | {'int': 4059} |
| `kind` | {'str': 4059} |
| `memAvailableKb` | {'int': 4059} |
| `memTotalKb` | {'int': 4059} |
| `otherPssKb` | {'int': 4059} |
| `processes` | {'int': 4059} |
| `pssFallbackProcesses` | {'int': 4059} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4059} |
| `boundedLogPssKb` | {'int': 4059} |
| `boxNodeOtherPssKb` | {'int': 4059} |
| `cookiePersistPssKb` | {'int': 4059} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4059} |
| `execDaemonWindowProcesses` | {'int': 4059} |
| `execDaemonWindowPssKb` | {'int': 4059} |
| `kind` | {'str': 4059} |
| `playwrightServerPssKb` | {'int': 4059} |
| `playwrightWorkerPssKb` | {'int': 4059} |
| `sandHostPssKb` | {'int': 4059} |
| `sessionSyncPssKb` | {'int': 4059} |
| `supervisorPssKb` | {'int': 4059} |
| `uaGovernorPssKb` | {'int': 4059} |
| `unrecognizedNodeProcesses` | {'int': 4059} |
| `unrecognizedNodePssKb` | {'int': 4059} |
| `webBotAuthPssKb` | {'int': 4059} |
| `windowRouterPssKb` | {'int': 4059} |
| `xfcePanelPssKb` | {'int': 4059} |
| `xvfbPssKb` | {'int': 4059} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 934} |
| `kind` | {'str': 934} |
| `source` | {'str': 934} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4059 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
