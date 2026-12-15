# sandbox_telemetry_parse — 2026-12-15 12:52:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2603782 lines=5715
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2540 |
| `process_role_sample` | 2540 |
| `store_fuse_start` | 627 |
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
| `chromeBrowserPssKb` | {'int': 2540} |
| `chromeGpuPssKb` | {'int': 2540} |
| `chromeOtherPssKb` | {'int': 2540} |
| `chromeProcesses` | {'int': 2540} |
| `chromeProfiles` | {'int': 2540} |
| `chromeRendererMaxPssKb` | {'int': 2540} |
| `chromeRendererPssKb` | {'int': 2540} |
| `chromeRenderers` | {'int': 2540} |
| `chromeTabs` | {'int': 2540} |
| `chromeTabsProbedProfiles` | {'int': 2540} |
| `chromeUtilityPssKb` | {'int': 2540} |
| `desktopPssKb` | {'int': 2540} |
| `hostPssKb` | {'int': 2540} |
| `kind` | {'str': 2540} |
| `memAvailableKb` | {'int': 2540} |
| `memTotalKb` | {'int': 2540} |
| `otherPssKb` | {'int': 2540} |
| `processes` | {'int': 2540} |
| `pssFallbackProcesses` | {'int': 2540} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2540} |
| `boundedLogPssKb` | {'int': 2540} |
| `boxNodeOtherPssKb` | {'int': 2540} |
| `cookiePersistPssKb` | {'int': 2540} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2540} |
| `execDaemonWindowProcesses` | {'int': 2540} |
| `execDaemonWindowPssKb` | {'int': 2540} |
| `kind` | {'str': 2540} |
| `playwrightServerPssKb` | {'int': 2540} |
| `playwrightWorkerPssKb` | {'int': 2540} |
| `sandHostPssKb` | {'int': 2540} |
| `sessionSyncPssKb` | {'int': 2540} |
| `supervisorPssKb` | {'int': 2540} |
| `uaGovernorPssKb` | {'int': 2540} |
| `unrecognizedNodeProcesses` | {'int': 2540} |
| `unrecognizedNodePssKb` | {'int': 2540} |
| `webBotAuthPssKb` | {'int': 2540} |
| `windowRouterPssKb` | {'int': 2540} |
| `xfcePanelPssKb` | {'int': 2540} |
| `xvfbPssKb` | {'int': 2540} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 627} |
| `kind` | {'str': 627} |
| `source` | {'str': 627} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2540 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
