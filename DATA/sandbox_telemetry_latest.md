# sandbox_telemetry_parse — 2026-12-16 22:32:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4088116 lines=8902
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3986 |
| `process_role_sample` | 3986 |
| `store_fuse_start` | 920 |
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
| `chromeBrowserPssKb` | {'int': 3986} |
| `chromeGpuPssKb` | {'int': 3986} |
| `chromeOtherPssKb` | {'int': 3986} |
| `chromeProcesses` | {'int': 3986} |
| `chromeProfiles` | {'int': 3986} |
| `chromeRendererMaxPssKb` | {'int': 3986} |
| `chromeRendererPssKb` | {'int': 3986} |
| `chromeRenderers` | {'int': 3986} |
| `chromeTabs` | {'int': 3986} |
| `chromeTabsProbedProfiles` | {'int': 3986} |
| `chromeUtilityPssKb` | {'int': 3986} |
| `desktopPssKb` | {'int': 3986} |
| `hostPssKb` | {'int': 3986} |
| `kind` | {'str': 3986} |
| `memAvailableKb` | {'int': 3986} |
| `memTotalKb` | {'int': 3986} |
| `otherPssKb` | {'int': 3986} |
| `processes` | {'int': 3986} |
| `pssFallbackProcesses` | {'int': 3986} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3986} |
| `boundedLogPssKb` | {'int': 3986} |
| `boxNodeOtherPssKb` | {'int': 3986} |
| `cookiePersistPssKb` | {'int': 3986} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3986} |
| `execDaemonWindowProcesses` | {'int': 3986} |
| `execDaemonWindowPssKb` | {'int': 3986} |
| `kind` | {'str': 3986} |
| `playwrightServerPssKb` | {'int': 3986} |
| `playwrightWorkerPssKb` | {'int': 3986} |
| `sandHostPssKb` | {'int': 3986} |
| `sessionSyncPssKb` | {'int': 3986} |
| `supervisorPssKb` | {'int': 3986} |
| `uaGovernorPssKb` | {'int': 3986} |
| `unrecognizedNodeProcesses` | {'int': 3986} |
| `unrecognizedNodePssKb` | {'int': 3986} |
| `webBotAuthPssKb` | {'int': 3986} |
| `windowRouterPssKb` | {'int': 3986} |
| `xfcePanelPssKb` | {'int': 3986} |
| `xvfbPssKb` | {'int': 3986} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 920} |
| `kind` | {'str': 920} |
| `source` | {'str': 920} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3986 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
