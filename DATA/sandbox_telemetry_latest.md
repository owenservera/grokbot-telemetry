# sandbox_telemetry_parse — 2026-12-15 14:18:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2665528 lines=5850
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2600 |
| `process_role_sample` | 2600 |
| `store_fuse_start` | 642 |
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
| `chromeBrowserPssKb` | {'int': 2600} |
| `chromeGpuPssKb` | {'int': 2600} |
| `chromeOtherPssKb` | {'int': 2600} |
| `chromeProcesses` | {'int': 2600} |
| `chromeProfiles` | {'int': 2600} |
| `chromeRendererMaxPssKb` | {'int': 2600} |
| `chromeRendererPssKb` | {'int': 2600} |
| `chromeRenderers` | {'int': 2600} |
| `chromeTabs` | {'int': 2600} |
| `chromeTabsProbedProfiles` | {'int': 2600} |
| `chromeUtilityPssKb` | {'int': 2600} |
| `desktopPssKb` | {'int': 2600} |
| `hostPssKb` | {'int': 2600} |
| `kind` | {'str': 2600} |
| `memAvailableKb` | {'int': 2600} |
| `memTotalKb` | {'int': 2600} |
| `otherPssKb` | {'int': 2600} |
| `processes` | {'int': 2600} |
| `pssFallbackProcesses` | {'int': 2600} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2600} |
| `boundedLogPssKb` | {'int': 2600} |
| `boxNodeOtherPssKb` | {'int': 2600} |
| `cookiePersistPssKb` | {'int': 2600} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2600} |
| `execDaemonWindowProcesses` | {'int': 2600} |
| `execDaemonWindowPssKb` | {'int': 2600} |
| `kind` | {'str': 2600} |
| `playwrightServerPssKb` | {'int': 2600} |
| `playwrightWorkerPssKb` | {'int': 2600} |
| `sandHostPssKb` | {'int': 2600} |
| `sessionSyncPssKb` | {'int': 2600} |
| `supervisorPssKb` | {'int': 2600} |
| `uaGovernorPssKb` | {'int': 2600} |
| `unrecognizedNodeProcesses` | {'int': 2600} |
| `unrecognizedNodePssKb` | {'int': 2600} |
| `webBotAuthPssKb` | {'int': 2600} |
| `windowRouterPssKb` | {'int': 2600} |
| `xfcePanelPssKb` | {'int': 2600} |
| `xvfbPssKb` | {'int': 2600} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 642} |
| `kind` | {'str': 642} |
| `source` | {'str': 642} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2600 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
