# sandbox_telemetry_parse — 2026-12-16 06:56:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3382163 lines=7402
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3297 |
| `process_role_sample` | 3297 |
| `store_fuse_start` | 798 |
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
| `chromeBrowserPssKb` | {'int': 3297} |
| `chromeGpuPssKb` | {'int': 3297} |
| `chromeOtherPssKb` | {'int': 3297} |
| `chromeProcesses` | {'int': 3297} |
| `chromeProfiles` | {'int': 3297} |
| `chromeRendererMaxPssKb` | {'int': 3297} |
| `chromeRendererPssKb` | {'int': 3297} |
| `chromeRenderers` | {'int': 3297} |
| `chromeTabs` | {'int': 3297} |
| `chromeTabsProbedProfiles` | {'int': 3297} |
| `chromeUtilityPssKb` | {'int': 3297} |
| `desktopPssKb` | {'int': 3297} |
| `hostPssKb` | {'int': 3297} |
| `kind` | {'str': 3297} |
| `memAvailableKb` | {'int': 3297} |
| `memTotalKb` | {'int': 3297} |
| `otherPssKb` | {'int': 3297} |
| `processes` | {'int': 3297} |
| `pssFallbackProcesses` | {'int': 3297} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3297} |
| `boundedLogPssKb` | {'int': 3297} |
| `boxNodeOtherPssKb` | {'int': 3297} |
| `cookiePersistPssKb` | {'int': 3297} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3297} |
| `execDaemonWindowProcesses` | {'int': 3297} |
| `execDaemonWindowPssKb` | {'int': 3297} |
| `kind` | {'str': 3297} |
| `playwrightServerPssKb` | {'int': 3297} |
| `playwrightWorkerPssKb` | {'int': 3297} |
| `sandHostPssKb` | {'int': 3297} |
| `sessionSyncPssKb` | {'int': 3297} |
| `supervisorPssKb` | {'int': 3297} |
| `uaGovernorPssKb` | {'int': 3297} |
| `unrecognizedNodeProcesses` | {'int': 3297} |
| `unrecognizedNodePssKb` | {'int': 3297} |
| `webBotAuthPssKb` | {'int': 3297} |
| `windowRouterPssKb` | {'int': 3297} |
| `xfcePanelPssKb` | {'int': 3297} |
| `xvfbPssKb` | {'int': 3297} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 798} |
| `kind` | {'str': 798} |
| `source` | {'str': 798} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3297 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
