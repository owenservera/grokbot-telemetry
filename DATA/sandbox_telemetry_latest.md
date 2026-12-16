# sandbox_telemetry_parse — 2026-12-16 01:27:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3156628 lines=6910
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3078 |
| `process_role_sample` | 3078 |
| `store_fuse_start` | 744 |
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
| `chromeBrowserPssKb` | {'int': 3078} |
| `chromeGpuPssKb` | {'int': 3078} |
| `chromeOtherPssKb` | {'int': 3078} |
| `chromeProcesses` | {'int': 3078} |
| `chromeProfiles` | {'int': 3078} |
| `chromeRendererMaxPssKb` | {'int': 3078} |
| `chromeRendererPssKb` | {'int': 3078} |
| `chromeRenderers` | {'int': 3078} |
| `chromeTabs` | {'int': 3078} |
| `chromeTabsProbedProfiles` | {'int': 3078} |
| `chromeUtilityPssKb` | {'int': 3078} |
| `desktopPssKb` | {'int': 3078} |
| `hostPssKb` | {'int': 3078} |
| `kind` | {'str': 3078} |
| `memAvailableKb` | {'int': 3078} |
| `memTotalKb` | {'int': 3078} |
| `otherPssKb` | {'int': 3078} |
| `processes` | {'int': 3078} |
| `pssFallbackProcesses` | {'int': 3078} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3078} |
| `boundedLogPssKb` | {'int': 3078} |
| `boxNodeOtherPssKb` | {'int': 3078} |
| `cookiePersistPssKb` | {'int': 3078} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3078} |
| `execDaemonWindowProcesses` | {'int': 3078} |
| `execDaemonWindowPssKb` | {'int': 3078} |
| `kind` | {'str': 3078} |
| `playwrightServerPssKb` | {'int': 3078} |
| `playwrightWorkerPssKb` | {'int': 3078} |
| `sandHostPssKb` | {'int': 3078} |
| `sessionSyncPssKb` | {'int': 3078} |
| `supervisorPssKb` | {'int': 3078} |
| `uaGovernorPssKb` | {'int': 3078} |
| `unrecognizedNodeProcesses` | {'int': 3078} |
| `unrecognizedNodePssKb` | {'int': 3078} |
| `webBotAuthPssKb` | {'int': 3078} |
| `windowRouterPssKb` | {'int': 3078} |
| `xfcePanelPssKb` | {'int': 3078} |
| `xvfbPssKb` | {'int': 3078} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 744} |
| `kind` | {'str': 744} |
| `source` | {'str': 744} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3078 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
