# sandbox_telemetry_parse — 2026-12-22 16:14:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7708681 lines=16721
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7521 |
| `process_role_sample` | 7521 |
| `store_fuse_start` | 1667 |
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
| `chromeBrowserPssKb` | {'int': 7521} |
| `chromeGpuPssKb` | {'int': 7521} |
| `chromeOtherPssKb` | {'int': 7521} |
| `chromeProcesses` | {'int': 7521} |
| `chromeProfiles` | {'int': 7521} |
| `chromeRendererMaxPssKb` | {'int': 7521} |
| `chromeRendererPssKb` | {'int': 7521} |
| `chromeRenderers` | {'int': 7521} |
| `chromeTabs` | {'int': 7521} |
| `chromeTabsProbedProfiles` | {'int': 7521} |
| `chromeUtilityPssKb` | {'int': 7521} |
| `desktopPssKb` | {'int': 7521} |
| `hostPssKb` | {'int': 7521} |
| `kind` | {'str': 7521} |
| `memAvailableKb` | {'int': 7521} |
| `memTotalKb` | {'int': 7521} |
| `otherPssKb` | {'int': 7521} |
| `processes` | {'int': 7521} |
| `pssFallbackProcesses` | {'int': 7521} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7521} |
| `boundedLogPssKb` | {'int': 7521} |
| `boxNodeOtherPssKb` | {'int': 7521} |
| `cookiePersistPssKb` | {'int': 7521} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7521} |
| `execDaemonWindowProcesses` | {'int': 7521} |
| `execDaemonWindowPssKb` | {'int': 7521} |
| `kind` | {'str': 7521} |
| `playwrightServerPssKb` | {'int': 7521} |
| `playwrightWorkerPssKb` | {'int': 7521} |
| `sandHostPssKb` | {'int': 7521} |
| `sessionSyncPssKb` | {'int': 7521} |
| `supervisorPssKb` | {'int': 7521} |
| `uaGovernorPssKb` | {'int': 7521} |
| `unrecognizedNodeProcesses` | {'int': 7521} |
| `unrecognizedNodePssKb` | {'int': 7521} |
| `webBotAuthPssKb` | {'int': 7521} |
| `windowRouterPssKb` | {'int': 7521} |
| `xfcePanelPssKb` | {'int': 7521} |
| `xvfbPssKb` | {'int': 7521} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1667} |
| `kind` | {'str': 1667} |
| `source` | {'str': 1667} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7521 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
