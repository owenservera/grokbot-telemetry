# sandbox_telemetry_parse — 2026-12-23 04:07:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8187377 lines=17764
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7986 |
| `process_role_sample` | 7986 |
| `store_fuse_start` | 1780 |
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
| `chromeBrowserPssKb` | {'int': 7986} |
| `chromeGpuPssKb` | {'int': 7986} |
| `chromeOtherPssKb` | {'int': 7986} |
| `chromeProcesses` | {'int': 7986} |
| `chromeProfiles` | {'int': 7986} |
| `chromeRendererMaxPssKb` | {'int': 7986} |
| `chromeRendererPssKb` | {'int': 7986} |
| `chromeRenderers` | {'int': 7986} |
| `chromeTabs` | {'int': 7986} |
| `chromeTabsProbedProfiles` | {'int': 7986} |
| `chromeUtilityPssKb` | {'int': 7986} |
| `desktopPssKb` | {'int': 7986} |
| `hostPssKb` | {'int': 7986} |
| `kind` | {'str': 7986} |
| `memAvailableKb` | {'int': 7986} |
| `memTotalKb` | {'int': 7986} |
| `otherPssKb` | {'int': 7986} |
| `processes` | {'int': 7986} |
| `pssFallbackProcesses` | {'int': 7986} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7986} |
| `boundedLogPssKb` | {'int': 7986} |
| `boxNodeOtherPssKb` | {'int': 7986} |
| `cookiePersistPssKb` | {'int': 7986} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7986} |
| `execDaemonWindowProcesses` | {'int': 7986} |
| `execDaemonWindowPssKb` | {'int': 7986} |
| `kind` | {'str': 7986} |
| `playwrightServerPssKb` | {'int': 7986} |
| `playwrightWorkerPssKb` | {'int': 7986} |
| `sandHostPssKb` | {'int': 7986} |
| `sessionSyncPssKb` | {'int': 7986} |
| `supervisorPssKb` | {'int': 7986} |
| `uaGovernorPssKb` | {'int': 7986} |
| `unrecognizedNodeProcesses` | {'int': 7986} |
| `unrecognizedNodePssKb` | {'int': 7986} |
| `webBotAuthPssKb` | {'int': 7986} |
| `windowRouterPssKb` | {'int': 7986} |
| `xfcePanelPssKb` | {'int': 7986} |
| `xvfbPssKb` | {'int': 7986} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1780} |
| `kind` | {'str': 1780} |
| `source` | {'str': 1780} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7986 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
