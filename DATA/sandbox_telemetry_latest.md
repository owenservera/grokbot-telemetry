# sandbox_telemetry_parse — 2026-12-16 17:18:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3850122 lines=8393
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3754 |
| `process_role_sample` | 3754 |
| `store_fuse_start` | 875 |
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
| `chromeBrowserPssKb` | {'int': 3754} |
| `chromeGpuPssKb` | {'int': 3754} |
| `chromeOtherPssKb` | {'int': 3754} |
| `chromeProcesses` | {'int': 3754} |
| `chromeProfiles` | {'int': 3754} |
| `chromeRendererMaxPssKb` | {'int': 3754} |
| `chromeRendererPssKb` | {'int': 3754} |
| `chromeRenderers` | {'int': 3754} |
| `chromeTabs` | {'int': 3754} |
| `chromeTabsProbedProfiles` | {'int': 3754} |
| `chromeUtilityPssKb` | {'int': 3754} |
| `desktopPssKb` | {'int': 3754} |
| `hostPssKb` | {'int': 3754} |
| `kind` | {'str': 3754} |
| `memAvailableKb` | {'int': 3754} |
| `memTotalKb` | {'int': 3754} |
| `otherPssKb` | {'int': 3754} |
| `processes` | {'int': 3754} |
| `pssFallbackProcesses` | {'int': 3754} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3754} |
| `boundedLogPssKb` | {'int': 3754} |
| `boxNodeOtherPssKb` | {'int': 3754} |
| `cookiePersistPssKb` | {'int': 3754} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3754} |
| `execDaemonWindowProcesses` | {'int': 3754} |
| `execDaemonWindowPssKb` | {'int': 3754} |
| `kind` | {'str': 3754} |
| `playwrightServerPssKb` | {'int': 3754} |
| `playwrightWorkerPssKb` | {'int': 3754} |
| `sandHostPssKb` | {'int': 3754} |
| `sessionSyncPssKb` | {'int': 3754} |
| `supervisorPssKb` | {'int': 3754} |
| `uaGovernorPssKb` | {'int': 3754} |
| `unrecognizedNodeProcesses` | {'int': 3754} |
| `unrecognizedNodePssKb` | {'int': 3754} |
| `webBotAuthPssKb` | {'int': 3754} |
| `windowRouterPssKb` | {'int': 3754} |
| `xfcePanelPssKb` | {'int': 3754} |
| `xvfbPssKb` | {'int': 3754} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 875} |
| `kind` | {'str': 875} |
| `source` | {'str': 875} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3754 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
