# sandbox_telemetry_parse — 2026-12-22 15:53:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7695240 lines=16691
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7508 |
| `process_role_sample` | 7508 |
| `store_fuse_start` | 1663 |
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
| `chromeBrowserPssKb` | {'int': 7508} |
| `chromeGpuPssKb` | {'int': 7508} |
| `chromeOtherPssKb` | {'int': 7508} |
| `chromeProcesses` | {'int': 7508} |
| `chromeProfiles` | {'int': 7508} |
| `chromeRendererMaxPssKb` | {'int': 7508} |
| `chromeRendererPssKb` | {'int': 7508} |
| `chromeRenderers` | {'int': 7508} |
| `chromeTabs` | {'int': 7508} |
| `chromeTabsProbedProfiles` | {'int': 7508} |
| `chromeUtilityPssKb` | {'int': 7508} |
| `desktopPssKb` | {'int': 7508} |
| `hostPssKb` | {'int': 7508} |
| `kind` | {'str': 7508} |
| `memAvailableKb` | {'int': 7508} |
| `memTotalKb` | {'int': 7508} |
| `otherPssKb` | {'int': 7508} |
| `processes` | {'int': 7508} |
| `pssFallbackProcesses` | {'int': 7508} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7508} |
| `boundedLogPssKb` | {'int': 7508} |
| `boxNodeOtherPssKb` | {'int': 7508} |
| `cookiePersistPssKb` | {'int': 7508} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7508} |
| `execDaemonWindowProcesses` | {'int': 7508} |
| `execDaemonWindowPssKb` | {'int': 7508} |
| `kind` | {'str': 7508} |
| `playwrightServerPssKb` | {'int': 7508} |
| `playwrightWorkerPssKb` | {'int': 7508} |
| `sandHostPssKb` | {'int': 7508} |
| `sessionSyncPssKb` | {'int': 7508} |
| `supervisorPssKb` | {'int': 7508} |
| `uaGovernorPssKb` | {'int': 7508} |
| `unrecognizedNodeProcesses` | {'int': 7508} |
| `unrecognizedNodePssKb` | {'int': 7508} |
| `webBotAuthPssKb` | {'int': 7508} |
| `windowRouterPssKb` | {'int': 7508} |
| `xfcePanelPssKb` | {'int': 7508} |
| `xvfbPssKb` | {'int': 7508} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1663} |
| `kind` | {'str': 1663} |
| `source` | {'str': 1663} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7508 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
