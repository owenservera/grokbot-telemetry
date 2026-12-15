# sandbox_telemetry_parse — 2026-12-15 10:18:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2486741 lines=5462
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2426 |
| `process_role_sample` | 2426 |
| `store_fuse_start` | 602 |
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
| `chromeBrowserPssKb` | {'int': 2426} |
| `chromeGpuPssKb` | {'int': 2426} |
| `chromeOtherPssKb` | {'int': 2426} |
| `chromeProcesses` | {'int': 2426} |
| `chromeProfiles` | {'int': 2426} |
| `chromeRendererMaxPssKb` | {'int': 2426} |
| `chromeRendererPssKb` | {'int': 2426} |
| `chromeRenderers` | {'int': 2426} |
| `chromeTabs` | {'int': 2426} |
| `chromeTabsProbedProfiles` | {'int': 2426} |
| `chromeUtilityPssKb` | {'int': 2426} |
| `desktopPssKb` | {'int': 2426} |
| `hostPssKb` | {'int': 2426} |
| `kind` | {'str': 2426} |
| `memAvailableKb` | {'int': 2426} |
| `memTotalKb` | {'int': 2426} |
| `otherPssKb` | {'int': 2426} |
| `processes` | {'int': 2426} |
| `pssFallbackProcesses` | {'int': 2426} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2426} |
| `boundedLogPssKb` | {'int': 2426} |
| `boxNodeOtherPssKb` | {'int': 2426} |
| `cookiePersistPssKb` | {'int': 2426} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2426} |
| `execDaemonWindowProcesses` | {'int': 2426} |
| `execDaemonWindowPssKb` | {'int': 2426} |
| `kind` | {'str': 2426} |
| `playwrightServerPssKb` | {'int': 2426} |
| `playwrightWorkerPssKb` | {'int': 2426} |
| `sandHostPssKb` | {'int': 2426} |
| `sessionSyncPssKb` | {'int': 2426} |
| `supervisorPssKb` | {'int': 2426} |
| `uaGovernorPssKb` | {'int': 2426} |
| `unrecognizedNodeProcesses` | {'int': 2426} |
| `unrecognizedNodePssKb` | {'int': 2426} |
| `webBotAuthPssKb` | {'int': 2426} |
| `windowRouterPssKb` | {'int': 2426} |
| `xfcePanelPssKb` | {'int': 2426} |
| `xvfbPssKb` | {'int': 2426} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 602} |
| `kind` | {'str': 602} |
| `source` | {'str': 602} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2426 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
