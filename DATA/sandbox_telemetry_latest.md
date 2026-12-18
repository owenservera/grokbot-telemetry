# sandbox_telemetry_parse — 2026-12-18 01:24:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5309266 lines=11522
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5176 |
| `process_role_sample` | 5176 |
| `store_fuse_start` | 1160 |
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
| `chromeBrowserPssKb` | {'int': 5176} |
| `chromeGpuPssKb` | {'int': 5176} |
| `chromeOtherPssKb` | {'int': 5176} |
| `chromeProcesses` | {'int': 5176} |
| `chromeProfiles` | {'int': 5176} |
| `chromeRendererMaxPssKb` | {'int': 5176} |
| `chromeRendererPssKb` | {'int': 5176} |
| `chromeRenderers` | {'int': 5176} |
| `chromeTabs` | {'int': 5176} |
| `chromeTabsProbedProfiles` | {'int': 5176} |
| `chromeUtilityPssKb` | {'int': 5176} |
| `desktopPssKb` | {'int': 5176} |
| `hostPssKb` | {'int': 5176} |
| `kind` | {'str': 5176} |
| `memAvailableKb` | {'int': 5176} |
| `memTotalKb` | {'int': 5176} |
| `otherPssKb` | {'int': 5176} |
| `processes` | {'int': 5176} |
| `pssFallbackProcesses` | {'int': 5176} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5176} |
| `boundedLogPssKb` | {'int': 5176} |
| `boxNodeOtherPssKb` | {'int': 5176} |
| `cookiePersistPssKb` | {'int': 5176} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5176} |
| `execDaemonWindowProcesses` | {'int': 5176} |
| `execDaemonWindowPssKb` | {'int': 5176} |
| `kind` | {'str': 5176} |
| `playwrightServerPssKb` | {'int': 5176} |
| `playwrightWorkerPssKb` | {'int': 5176} |
| `sandHostPssKb` | {'int': 5176} |
| `sessionSyncPssKb` | {'int': 5176} |
| `supervisorPssKb` | {'int': 5176} |
| `uaGovernorPssKb` | {'int': 5176} |
| `unrecognizedNodeProcesses` | {'int': 5176} |
| `unrecognizedNodePssKb` | {'int': 5176} |
| `webBotAuthPssKb` | {'int': 5176} |
| `windowRouterPssKb` | {'int': 5176} |
| `xfcePanelPssKb` | {'int': 5176} |
| `xvfbPssKb` | {'int': 5176} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1160} |
| `kind` | {'str': 1160} |
| `source` | {'str': 1160} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5176 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
