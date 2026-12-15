# sandbox_telemetry_parse — 2026-12-15 22:36:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3033982 lines=6641
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2959 |
| `process_role_sample` | 2959 |
| `store_fuse_start` | 713 |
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
| `chromeBrowserPssKb` | {'int': 2959} |
| `chromeGpuPssKb` | {'int': 2959} |
| `chromeOtherPssKb` | {'int': 2959} |
| `chromeProcesses` | {'int': 2959} |
| `chromeProfiles` | {'int': 2959} |
| `chromeRendererMaxPssKb` | {'int': 2959} |
| `chromeRendererPssKb` | {'int': 2959} |
| `chromeRenderers` | {'int': 2959} |
| `chromeTabs` | {'int': 2959} |
| `chromeTabsProbedProfiles` | {'int': 2959} |
| `chromeUtilityPssKb` | {'int': 2959} |
| `desktopPssKb` | {'int': 2959} |
| `hostPssKb` | {'int': 2959} |
| `kind` | {'str': 2959} |
| `memAvailableKb` | {'int': 2959} |
| `memTotalKb` | {'int': 2959} |
| `otherPssKb` | {'int': 2959} |
| `processes` | {'int': 2959} |
| `pssFallbackProcesses` | {'int': 2959} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2959} |
| `boundedLogPssKb` | {'int': 2959} |
| `boxNodeOtherPssKb` | {'int': 2959} |
| `cookiePersistPssKb` | {'int': 2959} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2959} |
| `execDaemonWindowProcesses` | {'int': 2959} |
| `execDaemonWindowPssKb` | {'int': 2959} |
| `kind` | {'str': 2959} |
| `playwrightServerPssKb` | {'int': 2959} |
| `playwrightWorkerPssKb` | {'int': 2959} |
| `sandHostPssKb` | {'int': 2959} |
| `sessionSyncPssKb` | {'int': 2959} |
| `supervisorPssKb` | {'int': 2959} |
| `uaGovernorPssKb` | {'int': 2959} |
| `unrecognizedNodeProcesses` | {'int': 2959} |
| `unrecognizedNodePssKb` | {'int': 2959} |
| `webBotAuthPssKb` | {'int': 2959} |
| `windowRouterPssKb` | {'int': 2959} |
| `xfcePanelPssKb` | {'int': 2959} |
| `xvfbPssKb` | {'int': 2959} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 713} |
| `kind` | {'str': 713} |
| `source` | {'str': 713} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2959 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
