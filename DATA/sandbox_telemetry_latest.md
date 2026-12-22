# sandbox_telemetry_parse — 2026-12-22 01:33:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7108948 lines=15414
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6937 |
| `process_role_sample` | 6937 |
| `store_fuse_start` | 1528 |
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
| `chromeBrowserPssKb` | {'int': 6937} |
| `chromeGpuPssKb` | {'int': 6937} |
| `chromeOtherPssKb` | {'int': 6937} |
| `chromeProcesses` | {'int': 6937} |
| `chromeProfiles` | {'int': 6937} |
| `chromeRendererMaxPssKb` | {'int': 6937} |
| `chromeRendererPssKb` | {'int': 6937} |
| `chromeRenderers` | {'int': 6937} |
| `chromeTabs` | {'int': 6937} |
| `chromeTabsProbedProfiles` | {'int': 6937} |
| `chromeUtilityPssKb` | {'int': 6937} |
| `desktopPssKb` | {'int': 6937} |
| `hostPssKb` | {'int': 6937} |
| `kind` | {'str': 6937} |
| `memAvailableKb` | {'int': 6937} |
| `memTotalKb` | {'int': 6937} |
| `otherPssKb` | {'int': 6937} |
| `processes` | {'int': 6937} |
| `pssFallbackProcesses` | {'int': 6937} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6937} |
| `boundedLogPssKb` | {'int': 6937} |
| `boxNodeOtherPssKb` | {'int': 6937} |
| `cookiePersistPssKb` | {'int': 6937} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6937} |
| `execDaemonWindowProcesses` | {'int': 6937} |
| `execDaemonWindowPssKb` | {'int': 6937} |
| `kind` | {'str': 6937} |
| `playwrightServerPssKb` | {'int': 6937} |
| `playwrightWorkerPssKb` | {'int': 6937} |
| `sandHostPssKb` | {'int': 6937} |
| `sessionSyncPssKb` | {'int': 6937} |
| `supervisorPssKb` | {'int': 6937} |
| `uaGovernorPssKb` | {'int': 6937} |
| `unrecognizedNodeProcesses` | {'int': 6937} |
| `unrecognizedNodePssKb` | {'int': 6937} |
| `webBotAuthPssKb` | {'int': 6937} |
| `windowRouterPssKb` | {'int': 6937} |
| `xfcePanelPssKb` | {'int': 6937} |
| `xvfbPssKb` | {'int': 6937} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1528} |
| `kind` | {'str': 1528} |
| `source` | {'str': 1528} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6937 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
