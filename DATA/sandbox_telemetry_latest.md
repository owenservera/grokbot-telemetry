# sandbox_telemetry_parse — 2026-12-22 14:26:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7636557 lines=16563
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7451 |
| `process_role_sample` | 7451 |
| `store_fuse_start` | 1649 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7451} |
| `chromeGpuPssKb` | {'int': 7451} |
| `chromeOtherPssKb` | {'int': 7451} |
| `chromeProcesses` | {'int': 7451} |
| `chromeProfiles` | {'int': 7451} |
| `chromeRendererMaxPssKb` | {'int': 7451} |
| `chromeRendererPssKb` | {'int': 7451} |
| `chromeRenderers` | {'int': 7451} |
| `chromeTabs` | {'int': 7451} |
| `chromeTabsProbedProfiles` | {'int': 7451} |
| `chromeUtilityPssKb` | {'int': 7451} |
| `desktopPssKb` | {'int': 7451} |
| `hostPssKb` | {'int': 7451} |
| `kind` | {'str': 7451} |
| `memAvailableKb` | {'int': 7451} |
| `memTotalKb` | {'int': 7451} |
| `otherPssKb` | {'int': 7451} |
| `processes` | {'int': 7451} |
| `pssFallbackProcesses` | {'int': 7451} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7451} |
| `boundedLogPssKb` | {'int': 7451} |
| `boxNodeOtherPssKb` | {'int': 7451} |
| `cookiePersistPssKb` | {'int': 7451} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7451} |
| `execDaemonWindowProcesses` | {'int': 7451} |
| `execDaemonWindowPssKb` | {'int': 7451} |
| `kind` | {'str': 7451} |
| `playwrightServerPssKb` | {'int': 7451} |
| `playwrightWorkerPssKb` | {'int': 7451} |
| `sandHostPssKb` | {'int': 7451} |
| `sessionSyncPssKb` | {'int': 7451} |
| `supervisorPssKb` | {'int': 7451} |
| `uaGovernorPssKb` | {'int': 7451} |
| `unrecognizedNodeProcesses` | {'int': 7451} |
| `unrecognizedNodePssKb` | {'int': 7451} |
| `webBotAuthPssKb` | {'int': 7451} |
| `windowRouterPssKb` | {'int': 7451} |
| `xfcePanelPssKb` | {'int': 7451} |
| `xvfbPssKb` | {'int': 7451} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1649} |
| `kind` | {'str': 1649} |
| `source` | {'str': 1649} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7451 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
