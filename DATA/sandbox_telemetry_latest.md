# sandbox_telemetry_parse — 2026-12-15 16:12:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2745598 lines=6023
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2678 |
| `process_role_sample` | 2678 |
| `store_fuse_start` | 659 |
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
| `chromeBrowserPssKb` | {'int': 2678} |
| `chromeGpuPssKb` | {'int': 2678} |
| `chromeOtherPssKb` | {'int': 2678} |
| `chromeProcesses` | {'int': 2678} |
| `chromeProfiles` | {'int': 2678} |
| `chromeRendererMaxPssKb` | {'int': 2678} |
| `chromeRendererPssKb` | {'int': 2678} |
| `chromeRenderers` | {'int': 2678} |
| `chromeTabs` | {'int': 2678} |
| `chromeTabsProbedProfiles` | {'int': 2678} |
| `chromeUtilityPssKb` | {'int': 2678} |
| `desktopPssKb` | {'int': 2678} |
| `hostPssKb` | {'int': 2678} |
| `kind` | {'str': 2678} |
| `memAvailableKb` | {'int': 2678} |
| `memTotalKb` | {'int': 2678} |
| `otherPssKb` | {'int': 2678} |
| `processes` | {'int': 2678} |
| `pssFallbackProcesses` | {'int': 2678} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2678} |
| `boundedLogPssKb` | {'int': 2678} |
| `boxNodeOtherPssKb` | {'int': 2678} |
| `cookiePersistPssKb` | {'int': 2678} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2678} |
| `execDaemonWindowProcesses` | {'int': 2678} |
| `execDaemonWindowPssKb` | {'int': 2678} |
| `kind` | {'str': 2678} |
| `playwrightServerPssKb` | {'int': 2678} |
| `playwrightWorkerPssKb` | {'int': 2678} |
| `sandHostPssKb` | {'int': 2678} |
| `sessionSyncPssKb` | {'int': 2678} |
| `supervisorPssKb` | {'int': 2678} |
| `uaGovernorPssKb` | {'int': 2678} |
| `unrecognizedNodeProcesses` | {'int': 2678} |
| `unrecognizedNodePssKb` | {'int': 2678} |
| `webBotAuthPssKb` | {'int': 2678} |
| `windowRouterPssKb` | {'int': 2678} |
| `xfcePanelPssKb` | {'int': 2678} |
| `xvfbPssKb` | {'int': 2678} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 659} |
| `kind` | {'str': 659} |
| `source` | {'str': 659} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2678 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
