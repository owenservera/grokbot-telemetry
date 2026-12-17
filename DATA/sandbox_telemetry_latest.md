# sandbox_telemetry_parse — 2026-12-17 15:40:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4883224 lines=10605
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4761 |
| `process_role_sample` | 4761 |
| `store_fuse_start` | 1073 |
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
| `chromeBrowserPssKb` | {'int': 4761} |
| `chromeGpuPssKb` | {'int': 4761} |
| `chromeOtherPssKb` | {'int': 4761} |
| `chromeProcesses` | {'int': 4761} |
| `chromeProfiles` | {'int': 4761} |
| `chromeRendererMaxPssKb` | {'int': 4761} |
| `chromeRendererPssKb` | {'int': 4761} |
| `chromeRenderers` | {'int': 4761} |
| `chromeTabs` | {'int': 4761} |
| `chromeTabsProbedProfiles` | {'int': 4761} |
| `chromeUtilityPssKb` | {'int': 4761} |
| `desktopPssKb` | {'int': 4761} |
| `hostPssKb` | {'int': 4761} |
| `kind` | {'str': 4761} |
| `memAvailableKb` | {'int': 4761} |
| `memTotalKb` | {'int': 4761} |
| `otherPssKb` | {'int': 4761} |
| `processes` | {'int': 4761} |
| `pssFallbackProcesses` | {'int': 4761} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4761} |
| `boundedLogPssKb` | {'int': 4761} |
| `boxNodeOtherPssKb` | {'int': 4761} |
| `cookiePersistPssKb` | {'int': 4761} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4761} |
| `execDaemonWindowProcesses` | {'int': 4761} |
| `execDaemonWindowPssKb` | {'int': 4761} |
| `kind` | {'str': 4761} |
| `playwrightServerPssKb` | {'int': 4761} |
| `playwrightWorkerPssKb` | {'int': 4761} |
| `sandHostPssKb` | {'int': 4761} |
| `sessionSyncPssKb` | {'int': 4761} |
| `supervisorPssKb` | {'int': 4761} |
| `uaGovernorPssKb` | {'int': 4761} |
| `unrecognizedNodeProcesses` | {'int': 4761} |
| `unrecognizedNodePssKb` | {'int': 4761} |
| `webBotAuthPssKb` | {'int': 4761} |
| `windowRouterPssKb` | {'int': 4761} |
| `xfcePanelPssKb` | {'int': 4761} |
| `xvfbPssKb` | {'int': 4761} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1073} |
| `kind` | {'str': 1073} |
| `source` | {'str': 1073} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4761 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
