# sandbox_telemetry_parse — 2026-12-16 08:54:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3475416 lines=7600
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3388 |
| `process_role_sample` | 3388 |
| `store_fuse_start` | 814 |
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
| `chromeBrowserPssKb` | {'int': 3388} |
| `chromeGpuPssKb` | {'int': 3388} |
| `chromeOtherPssKb` | {'int': 3388} |
| `chromeProcesses` | {'int': 3388} |
| `chromeProfiles` | {'int': 3388} |
| `chromeRendererMaxPssKb` | {'int': 3388} |
| `chromeRendererPssKb` | {'int': 3388} |
| `chromeRenderers` | {'int': 3388} |
| `chromeTabs` | {'int': 3388} |
| `chromeTabsProbedProfiles` | {'int': 3388} |
| `chromeUtilityPssKb` | {'int': 3388} |
| `desktopPssKb` | {'int': 3388} |
| `hostPssKb` | {'int': 3388} |
| `kind` | {'str': 3388} |
| `memAvailableKb` | {'int': 3388} |
| `memTotalKb` | {'int': 3388} |
| `otherPssKb` | {'int': 3388} |
| `processes` | {'int': 3388} |
| `pssFallbackProcesses` | {'int': 3388} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3388} |
| `boundedLogPssKb` | {'int': 3388} |
| `boxNodeOtherPssKb` | {'int': 3388} |
| `cookiePersistPssKb` | {'int': 3388} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3388} |
| `execDaemonWindowProcesses` | {'int': 3388} |
| `execDaemonWindowPssKb` | {'int': 3388} |
| `kind` | {'str': 3388} |
| `playwrightServerPssKb` | {'int': 3388} |
| `playwrightWorkerPssKb` | {'int': 3388} |
| `sandHostPssKb` | {'int': 3388} |
| `sessionSyncPssKb` | {'int': 3388} |
| `supervisorPssKb` | {'int': 3388} |
| `uaGovernorPssKb` | {'int': 3388} |
| `unrecognizedNodeProcesses` | {'int': 3388} |
| `unrecognizedNodePssKb` | {'int': 3388} |
| `webBotAuthPssKb` | {'int': 3388} |
| `windowRouterPssKb` | {'int': 3388} |
| `xfcePanelPssKb` | {'int': 3388} |
| `xvfbPssKb` | {'int': 3388} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 814} |
| `kind` | {'str': 814} |
| `source` | {'str': 814} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3388 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
