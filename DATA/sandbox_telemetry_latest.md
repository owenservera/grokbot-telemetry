# sandbox_telemetry_parse — 2026-12-14 23:44:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2034583 lines=4480
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1986 |
| `process_role_sample` | 1986 |
| `store_fuse_start` | 500 |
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
| `chromeBrowserPssKb` | {'int': 1986} |
| `chromeGpuPssKb` | {'int': 1986} |
| `chromeOtherPssKb` | {'int': 1986} |
| `chromeProcesses` | {'int': 1986} |
| `chromeProfiles` | {'int': 1986} |
| `chromeRendererMaxPssKb` | {'int': 1986} |
| `chromeRendererPssKb` | {'int': 1986} |
| `chromeRenderers` | {'int': 1986} |
| `chromeTabs` | {'int': 1986} |
| `chromeTabsProbedProfiles` | {'int': 1986} |
| `chromeUtilityPssKb` | {'int': 1986} |
| `desktopPssKb` | {'int': 1986} |
| `hostPssKb` | {'int': 1986} |
| `kind` | {'str': 1986} |
| `memAvailableKb` | {'int': 1986} |
| `memTotalKb` | {'int': 1986} |
| `otherPssKb` | {'int': 1986} |
| `processes` | {'int': 1986} |
| `pssFallbackProcesses` | {'int': 1986} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1986} |
| `boundedLogPssKb` | {'int': 1986} |
| `boxNodeOtherPssKb` | {'int': 1986} |
| `cookiePersistPssKb` | {'int': 1986} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1986} |
| `execDaemonWindowProcesses` | {'int': 1986} |
| `execDaemonWindowPssKb` | {'int': 1986} |
| `kind` | {'str': 1986} |
| `playwrightServerPssKb` | {'int': 1986} |
| `playwrightWorkerPssKb` | {'int': 1986} |
| `sandHostPssKb` | {'int': 1986} |
| `sessionSyncPssKb` | {'int': 1986} |
| `supervisorPssKb` | {'int': 1986} |
| `uaGovernorPssKb` | {'int': 1986} |
| `unrecognizedNodeProcesses` | {'int': 1986} |
| `unrecognizedNodePssKb` | {'int': 1986} |
| `webBotAuthPssKb` | {'int': 1986} |
| `windowRouterPssKb` | {'int': 1986} |
| `xfcePanelPssKb` | {'int': 1986} |
| `xvfbPssKb` | {'int': 1986} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 500} |
| `kind` | {'str': 500} |
| `source` | {'str': 500} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1986 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
