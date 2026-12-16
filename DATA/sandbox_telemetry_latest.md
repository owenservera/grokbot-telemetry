# sandbox_telemetry_parse — 2026-12-16 21:41:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4049015 lines=8817
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3948 |
| `process_role_sample` | 3948 |
| `store_fuse_start` | 911 |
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
| `chromeBrowserPssKb` | {'int': 3948} |
| `chromeGpuPssKb` | {'int': 3948} |
| `chromeOtherPssKb` | {'int': 3948} |
| `chromeProcesses` | {'int': 3948} |
| `chromeProfiles` | {'int': 3948} |
| `chromeRendererMaxPssKb` | {'int': 3948} |
| `chromeRendererPssKb` | {'int': 3948} |
| `chromeRenderers` | {'int': 3948} |
| `chromeTabs` | {'int': 3948} |
| `chromeTabsProbedProfiles` | {'int': 3948} |
| `chromeUtilityPssKb` | {'int': 3948} |
| `desktopPssKb` | {'int': 3948} |
| `hostPssKb` | {'int': 3948} |
| `kind` | {'str': 3948} |
| `memAvailableKb` | {'int': 3948} |
| `memTotalKb` | {'int': 3948} |
| `otherPssKb` | {'int': 3948} |
| `processes` | {'int': 3948} |
| `pssFallbackProcesses` | {'int': 3948} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3948} |
| `boundedLogPssKb` | {'int': 3948} |
| `boxNodeOtherPssKb` | {'int': 3948} |
| `cookiePersistPssKb` | {'int': 3948} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3948} |
| `execDaemonWindowProcesses` | {'int': 3948} |
| `execDaemonWindowPssKb` | {'int': 3948} |
| `kind` | {'str': 3948} |
| `playwrightServerPssKb` | {'int': 3948} |
| `playwrightWorkerPssKb` | {'int': 3948} |
| `sandHostPssKb` | {'int': 3948} |
| `sessionSyncPssKb` | {'int': 3948} |
| `supervisorPssKb` | {'int': 3948} |
| `uaGovernorPssKb` | {'int': 3948} |
| `unrecognizedNodeProcesses` | {'int': 3948} |
| `unrecognizedNodePssKb` | {'int': 3948} |
| `webBotAuthPssKb` | {'int': 3948} |
| `windowRouterPssKb` | {'int': 3948} |
| `xfcePanelPssKb` | {'int': 3948} |
| `xvfbPssKb` | {'int': 3948} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 911} |
| `kind` | {'str': 911} |
| `source` | {'str': 911} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3948 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
