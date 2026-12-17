# sandbox_telemetry_parse — 2026-12-17 07:21:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4495635 lines=9777
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4383 |
| `process_role_sample` | 4383 |
| `store_fuse_start` | 1001 |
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
| `chromeBrowserPssKb` | {'int': 4383} |
| `chromeGpuPssKb` | {'int': 4383} |
| `chromeOtherPssKb` | {'int': 4383} |
| `chromeProcesses` | {'int': 4383} |
| `chromeProfiles` | {'int': 4383} |
| `chromeRendererMaxPssKb` | {'int': 4383} |
| `chromeRendererPssKb` | {'int': 4383} |
| `chromeRenderers` | {'int': 4383} |
| `chromeTabs` | {'int': 4383} |
| `chromeTabsProbedProfiles` | {'int': 4383} |
| `chromeUtilityPssKb` | {'int': 4383} |
| `desktopPssKb` | {'int': 4383} |
| `hostPssKb` | {'int': 4383} |
| `kind` | {'str': 4383} |
| `memAvailableKb` | {'int': 4383} |
| `memTotalKb` | {'int': 4383} |
| `otherPssKb` | {'int': 4383} |
| `processes` | {'int': 4383} |
| `pssFallbackProcesses` | {'int': 4383} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4383} |
| `boundedLogPssKb` | {'int': 4383} |
| `boxNodeOtherPssKb` | {'int': 4383} |
| `cookiePersistPssKb` | {'int': 4383} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4383} |
| `execDaemonWindowProcesses` | {'int': 4383} |
| `execDaemonWindowPssKb` | {'int': 4383} |
| `kind` | {'str': 4383} |
| `playwrightServerPssKb` | {'int': 4383} |
| `playwrightWorkerPssKb` | {'int': 4383} |
| `sandHostPssKb` | {'int': 4383} |
| `sessionSyncPssKb` | {'int': 4383} |
| `supervisorPssKb` | {'int': 4383} |
| `uaGovernorPssKb` | {'int': 4383} |
| `unrecognizedNodeProcesses` | {'int': 4383} |
| `unrecognizedNodePssKb` | {'int': 4383} |
| `webBotAuthPssKb` | {'int': 4383} |
| `windowRouterPssKb` | {'int': 4383} |
| `xfcePanelPssKb` | {'int': 4383} |
| `xvfbPssKb` | {'int': 4383} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1001} |
| `kind` | {'str': 1001} |
| `source` | {'str': 1001} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4383 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
