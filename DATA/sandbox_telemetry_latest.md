# sandbox_telemetry_parse — 2026-12-15 09:42:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2461828 lines=5405
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2402 |
| `process_role_sample` | 2402 |
| `store_fuse_start` | 593 |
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
| `chromeBrowserPssKb` | {'int': 2402} |
| `chromeGpuPssKb` | {'int': 2402} |
| `chromeOtherPssKb` | {'int': 2402} |
| `chromeProcesses` | {'int': 2402} |
| `chromeProfiles` | {'int': 2402} |
| `chromeRendererMaxPssKb` | {'int': 2402} |
| `chromeRendererPssKb` | {'int': 2402} |
| `chromeRenderers` | {'int': 2402} |
| `chromeTabs` | {'int': 2402} |
| `chromeTabsProbedProfiles` | {'int': 2402} |
| `chromeUtilityPssKb` | {'int': 2402} |
| `desktopPssKb` | {'int': 2402} |
| `hostPssKb` | {'int': 2402} |
| `kind` | {'str': 2402} |
| `memAvailableKb` | {'int': 2402} |
| `memTotalKb` | {'int': 2402} |
| `otherPssKb` | {'int': 2402} |
| `processes` | {'int': 2402} |
| `pssFallbackProcesses` | {'int': 2402} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2402} |
| `boundedLogPssKb` | {'int': 2402} |
| `boxNodeOtherPssKb` | {'int': 2402} |
| `cookiePersistPssKb` | {'int': 2402} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2402} |
| `execDaemonWindowProcesses` | {'int': 2402} |
| `execDaemonWindowPssKb` | {'int': 2402} |
| `kind` | {'str': 2402} |
| `playwrightServerPssKb` | {'int': 2402} |
| `playwrightWorkerPssKb` | {'int': 2402} |
| `sandHostPssKb` | {'int': 2402} |
| `sessionSyncPssKb` | {'int': 2402} |
| `supervisorPssKb` | {'int': 2402} |
| `uaGovernorPssKb` | {'int': 2402} |
| `unrecognizedNodeProcesses` | {'int': 2402} |
| `unrecognizedNodePssKb` | {'int': 2402} |
| `webBotAuthPssKb` | {'int': 2402} |
| `windowRouterPssKb` | {'int': 2402} |
| `xfcePanelPssKb` | {'int': 2402} |
| `xvfbPssKb` | {'int': 2402} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 593} |
| `kind` | {'str': 593} |
| `source` | {'str': 593} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2402 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
