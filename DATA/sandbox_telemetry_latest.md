# sandbox_telemetry_parse — 2026-12-14 14:21:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1638065 lines=3622
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1600 |
| `process_role_sample` | 1600 |
| `store_fuse_start` | 414 |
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
| `chromeBrowserPssKb` | {'int': 1600} |
| `chromeGpuPssKb` | {'int': 1600} |
| `chromeOtherPssKb` | {'int': 1600} |
| `chromeProcesses` | {'int': 1600} |
| `chromeProfiles` | {'int': 1600} |
| `chromeRendererMaxPssKb` | {'int': 1600} |
| `chromeRendererPssKb` | {'int': 1600} |
| `chromeRenderers` | {'int': 1600} |
| `chromeTabs` | {'int': 1600} |
| `chromeTabsProbedProfiles` | {'int': 1600} |
| `chromeUtilityPssKb` | {'int': 1600} |
| `desktopPssKb` | {'int': 1600} |
| `hostPssKb` | {'int': 1600} |
| `kind` | {'str': 1600} |
| `memAvailableKb` | {'int': 1600} |
| `memTotalKb` | {'int': 1600} |
| `otherPssKb` | {'int': 1600} |
| `processes` | {'int': 1600} |
| `pssFallbackProcesses` | {'int': 1600} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1600} |
| `boundedLogPssKb` | {'int': 1600} |
| `boxNodeOtherPssKb` | {'int': 1600} |
| `cookiePersistPssKb` | {'int': 1600} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1600} |
| `execDaemonWindowProcesses` | {'int': 1600} |
| `execDaemonWindowPssKb` | {'int': 1600} |
| `kind` | {'str': 1600} |
| `playwrightServerPssKb` | {'int': 1600} |
| `playwrightWorkerPssKb` | {'int': 1600} |
| `sandHostPssKb` | {'int': 1600} |
| `sessionSyncPssKb` | {'int': 1600} |
| `supervisorPssKb` | {'int': 1600} |
| `uaGovernorPssKb` | {'int': 1600} |
| `unrecognizedNodeProcesses` | {'int': 1600} |
| `unrecognizedNodePssKb` | {'int': 1600} |
| `webBotAuthPssKb` | {'int': 1600} |
| `windowRouterPssKb` | {'int': 1600} |
| `xfcePanelPssKb` | {'int': 1600} |
| `xvfbPssKb` | {'int': 1600} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 414} |
| `kind` | {'str': 414} |
| `source` | {'str': 414} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1600 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
