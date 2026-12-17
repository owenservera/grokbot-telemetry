# sandbox_telemetry_parse — 2026-12-17 17:23:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4960138 lines=10769
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4836 |
| `process_role_sample` | 4836 |
| `store_fuse_start` | 1087 |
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
| `chromeBrowserPssKb` | {'int': 4836} |
| `chromeGpuPssKb` | {'int': 4836} |
| `chromeOtherPssKb` | {'int': 4836} |
| `chromeProcesses` | {'int': 4836} |
| `chromeProfiles` | {'int': 4836} |
| `chromeRendererMaxPssKb` | {'int': 4836} |
| `chromeRendererPssKb` | {'int': 4836} |
| `chromeRenderers` | {'int': 4836} |
| `chromeTabs` | {'int': 4836} |
| `chromeTabsProbedProfiles` | {'int': 4836} |
| `chromeUtilityPssKb` | {'int': 4836} |
| `desktopPssKb` | {'int': 4836} |
| `hostPssKb` | {'int': 4836} |
| `kind` | {'str': 4836} |
| `memAvailableKb` | {'int': 4836} |
| `memTotalKb` | {'int': 4836} |
| `otherPssKb` | {'int': 4836} |
| `processes` | {'int': 4836} |
| `pssFallbackProcesses` | {'int': 4836} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4836} |
| `boundedLogPssKb` | {'int': 4836} |
| `boxNodeOtherPssKb` | {'int': 4836} |
| `cookiePersistPssKb` | {'int': 4836} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4836} |
| `execDaemonWindowProcesses` | {'int': 4836} |
| `execDaemonWindowPssKb` | {'int': 4836} |
| `kind` | {'str': 4836} |
| `playwrightServerPssKb` | {'int': 4836} |
| `playwrightWorkerPssKb` | {'int': 4836} |
| `sandHostPssKb` | {'int': 4836} |
| `sessionSyncPssKb` | {'int': 4836} |
| `supervisorPssKb` | {'int': 4836} |
| `uaGovernorPssKb` | {'int': 4836} |
| `unrecognizedNodeProcesses` | {'int': 4836} |
| `unrecognizedNodePssKb` | {'int': 4836} |
| `webBotAuthPssKb` | {'int': 4836} |
| `windowRouterPssKb` | {'int': 4836} |
| `xfcePanelPssKb` | {'int': 4836} |
| `xvfbPssKb` | {'int': 4836} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1087} |
| `kind` | {'str': 1087} |
| `source` | {'str': 1087} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4836 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
