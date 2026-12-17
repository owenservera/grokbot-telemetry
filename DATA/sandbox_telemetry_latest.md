# sandbox_telemetry_parse — 2026-12-17 09:14:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4589785 lines=9976
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4475 |
| `process_role_sample` | 4475 |
| `store_fuse_start` | 1016 |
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
| `chromeBrowserPssKb` | {'int': 4475} |
| `chromeGpuPssKb` | {'int': 4475} |
| `chromeOtherPssKb` | {'int': 4475} |
| `chromeProcesses` | {'int': 4475} |
| `chromeProfiles` | {'int': 4475} |
| `chromeRendererMaxPssKb` | {'int': 4475} |
| `chromeRendererPssKb` | {'int': 4475} |
| `chromeRenderers` | {'int': 4475} |
| `chromeTabs` | {'int': 4475} |
| `chromeTabsProbedProfiles` | {'int': 4475} |
| `chromeUtilityPssKb` | {'int': 4475} |
| `desktopPssKb` | {'int': 4475} |
| `hostPssKb` | {'int': 4475} |
| `kind` | {'str': 4475} |
| `memAvailableKb` | {'int': 4475} |
| `memTotalKb` | {'int': 4475} |
| `otherPssKb` | {'int': 4475} |
| `processes` | {'int': 4475} |
| `pssFallbackProcesses` | {'int': 4475} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4475} |
| `boundedLogPssKb` | {'int': 4475} |
| `boxNodeOtherPssKb` | {'int': 4475} |
| `cookiePersistPssKb` | {'int': 4475} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4475} |
| `execDaemonWindowProcesses` | {'int': 4475} |
| `execDaemonWindowPssKb` | {'int': 4475} |
| `kind` | {'str': 4475} |
| `playwrightServerPssKb` | {'int': 4475} |
| `playwrightWorkerPssKb` | {'int': 4475} |
| `sandHostPssKb` | {'int': 4475} |
| `sessionSyncPssKb` | {'int': 4475} |
| `supervisorPssKb` | {'int': 4475} |
| `uaGovernorPssKb` | {'int': 4475} |
| `unrecognizedNodeProcesses` | {'int': 4475} |
| `unrecognizedNodePssKb` | {'int': 4475} |
| `webBotAuthPssKb` | {'int': 4475} |
| `windowRouterPssKb` | {'int': 4475} |
| `xfcePanelPssKb` | {'int': 4475} |
| `xvfbPssKb` | {'int': 4475} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1016} |
| `kind` | {'str': 1016} |
| `source` | {'str': 1016} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4475 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
