# sandbox_telemetry_parse — 2026-12-22 06:27:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7318481 lines=15869
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7142 |
| `process_role_sample` | 7142 |
| `store_fuse_start` | 1573 |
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
| `chromeBrowserPssKb` | {'int': 7142} |
| `chromeGpuPssKb` | {'int': 7142} |
| `chromeOtherPssKb` | {'int': 7142} |
| `chromeProcesses` | {'int': 7142} |
| `chromeProfiles` | {'int': 7142} |
| `chromeRendererMaxPssKb` | {'int': 7142} |
| `chromeRendererPssKb` | {'int': 7142} |
| `chromeRenderers` | {'int': 7142} |
| `chromeTabs` | {'int': 7142} |
| `chromeTabsProbedProfiles` | {'int': 7142} |
| `chromeUtilityPssKb` | {'int': 7142} |
| `desktopPssKb` | {'int': 7142} |
| `hostPssKb` | {'int': 7142} |
| `kind` | {'str': 7142} |
| `memAvailableKb` | {'int': 7142} |
| `memTotalKb` | {'int': 7142} |
| `otherPssKb` | {'int': 7142} |
| `processes` | {'int': 7142} |
| `pssFallbackProcesses` | {'int': 7142} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7142} |
| `boundedLogPssKb` | {'int': 7142} |
| `boxNodeOtherPssKb` | {'int': 7142} |
| `cookiePersistPssKb` | {'int': 7142} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7142} |
| `execDaemonWindowProcesses` | {'int': 7142} |
| `execDaemonWindowPssKb` | {'int': 7142} |
| `kind` | {'str': 7142} |
| `playwrightServerPssKb` | {'int': 7142} |
| `playwrightWorkerPssKb` | {'int': 7142} |
| `sandHostPssKb` | {'int': 7142} |
| `sessionSyncPssKb` | {'int': 7142} |
| `supervisorPssKb` | {'int': 7142} |
| `uaGovernorPssKb` | {'int': 7142} |
| `unrecognizedNodeProcesses` | {'int': 7142} |
| `unrecognizedNodePssKb` | {'int': 7142} |
| `webBotAuthPssKb` | {'int': 7142} |
| `windowRouterPssKb` | {'int': 7142} |
| `xfcePanelPssKb` | {'int': 7142} |
| `xvfbPssKb` | {'int': 7142} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1573} |
| `kind` | {'str': 1573} |
| `source` | {'str': 1573} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7142 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
