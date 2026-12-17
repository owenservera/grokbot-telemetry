# sandbox_telemetry_parse — 2026-12-17 21:03:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5122613 lines=11123
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4994 |
| `process_role_sample` | 4994 |
| `store_fuse_start` | 1125 |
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
| `chromeBrowserPssKb` | {'int': 4994} |
| `chromeGpuPssKb` | {'int': 4994} |
| `chromeOtherPssKb` | {'int': 4994} |
| `chromeProcesses` | {'int': 4994} |
| `chromeProfiles` | {'int': 4994} |
| `chromeRendererMaxPssKb` | {'int': 4994} |
| `chromeRendererPssKb` | {'int': 4994} |
| `chromeRenderers` | {'int': 4994} |
| `chromeTabs` | {'int': 4994} |
| `chromeTabsProbedProfiles` | {'int': 4994} |
| `chromeUtilityPssKb` | {'int': 4994} |
| `desktopPssKb` | {'int': 4994} |
| `hostPssKb` | {'int': 4994} |
| `kind` | {'str': 4994} |
| `memAvailableKb` | {'int': 4994} |
| `memTotalKb` | {'int': 4994} |
| `otherPssKb` | {'int': 4994} |
| `processes` | {'int': 4994} |
| `pssFallbackProcesses` | {'int': 4994} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4994} |
| `boundedLogPssKb` | {'int': 4994} |
| `boxNodeOtherPssKb` | {'int': 4994} |
| `cookiePersistPssKb` | {'int': 4994} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4994} |
| `execDaemonWindowProcesses` | {'int': 4994} |
| `execDaemonWindowPssKb` | {'int': 4994} |
| `kind` | {'str': 4994} |
| `playwrightServerPssKb` | {'int': 4994} |
| `playwrightWorkerPssKb` | {'int': 4994} |
| `sandHostPssKb` | {'int': 4994} |
| `sessionSyncPssKb` | {'int': 4994} |
| `supervisorPssKb` | {'int': 4994} |
| `uaGovernorPssKb` | {'int': 4994} |
| `unrecognizedNodeProcesses` | {'int': 4994} |
| `unrecognizedNodePssKb` | {'int': 4994} |
| `webBotAuthPssKb` | {'int': 4994} |
| `windowRouterPssKb` | {'int': 4994} |
| `xfcePanelPssKb` | {'int': 4994} |
| `xvfbPssKb` | {'int': 4994} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1125} |
| `kind` | {'str': 1125} |
| `source` | {'str': 1125} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4994 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
