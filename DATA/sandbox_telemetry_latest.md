# sandbox_telemetry_parse — 2026-12-22 06:30:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7321572 lines=15876
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7145 |
| `process_role_sample` | 7145 |
| `store_fuse_start` | 1574 |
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
| `chromeBrowserPssKb` | {'int': 7145} |
| `chromeGpuPssKb` | {'int': 7145} |
| `chromeOtherPssKb` | {'int': 7145} |
| `chromeProcesses` | {'int': 7145} |
| `chromeProfiles` | {'int': 7145} |
| `chromeRendererMaxPssKb` | {'int': 7145} |
| `chromeRendererPssKb` | {'int': 7145} |
| `chromeRenderers` | {'int': 7145} |
| `chromeTabs` | {'int': 7145} |
| `chromeTabsProbedProfiles` | {'int': 7145} |
| `chromeUtilityPssKb` | {'int': 7145} |
| `desktopPssKb` | {'int': 7145} |
| `hostPssKb` | {'int': 7145} |
| `kind` | {'str': 7145} |
| `memAvailableKb` | {'int': 7145} |
| `memTotalKb` | {'int': 7145} |
| `otherPssKb` | {'int': 7145} |
| `processes` | {'int': 7145} |
| `pssFallbackProcesses` | {'int': 7145} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7145} |
| `boundedLogPssKb` | {'int': 7145} |
| `boxNodeOtherPssKb` | {'int': 7145} |
| `cookiePersistPssKb` | {'int': 7145} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7145} |
| `execDaemonWindowProcesses` | {'int': 7145} |
| `execDaemonWindowPssKb` | {'int': 7145} |
| `kind` | {'str': 7145} |
| `playwrightServerPssKb` | {'int': 7145} |
| `playwrightWorkerPssKb` | {'int': 7145} |
| `sandHostPssKb` | {'int': 7145} |
| `sessionSyncPssKb` | {'int': 7145} |
| `supervisorPssKb` | {'int': 7145} |
| `uaGovernorPssKb` | {'int': 7145} |
| `unrecognizedNodeProcesses` | {'int': 7145} |
| `unrecognizedNodePssKb` | {'int': 7145} |
| `webBotAuthPssKb` | {'int': 7145} |
| `windowRouterPssKb` | {'int': 7145} |
| `xfcePanelPssKb` | {'int': 7145} |
| `xvfbPssKb` | {'int': 7145} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1574} |
| `kind` | {'str': 1574} |
| `source` | {'str': 1574} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7145 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
