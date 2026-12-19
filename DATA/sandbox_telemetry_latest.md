# sandbox_telemetry_parse — 2026-12-19 04:22:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6460195 lines=14017
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6302 |
| `process_role_sample` | 6302 |
| `store_fuse_start` | 1403 |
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
| `chromeBrowserPssKb` | {'int': 6302} |
| `chromeGpuPssKb` | {'int': 6302} |
| `chromeOtherPssKb` | {'int': 6302} |
| `chromeProcesses` | {'int': 6302} |
| `chromeProfiles` | {'int': 6302} |
| `chromeRendererMaxPssKb` | {'int': 6302} |
| `chromeRendererPssKb` | {'int': 6302} |
| `chromeRenderers` | {'int': 6302} |
| `chromeTabs` | {'int': 6302} |
| `chromeTabsProbedProfiles` | {'int': 6302} |
| `chromeUtilityPssKb` | {'int': 6302} |
| `desktopPssKb` | {'int': 6302} |
| `hostPssKb` | {'int': 6302} |
| `kind` | {'str': 6302} |
| `memAvailableKb` | {'int': 6302} |
| `memTotalKb` | {'int': 6302} |
| `otherPssKb` | {'int': 6302} |
| `processes` | {'int': 6302} |
| `pssFallbackProcesses` | {'int': 6302} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6302} |
| `boundedLogPssKb` | {'int': 6302} |
| `boxNodeOtherPssKb` | {'int': 6302} |
| `cookiePersistPssKb` | {'int': 6302} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6302} |
| `execDaemonWindowProcesses` | {'int': 6302} |
| `execDaemonWindowPssKb` | {'int': 6302} |
| `kind` | {'str': 6302} |
| `playwrightServerPssKb` | {'int': 6302} |
| `playwrightWorkerPssKb` | {'int': 6302} |
| `sandHostPssKb` | {'int': 6302} |
| `sessionSyncPssKb` | {'int': 6302} |
| `supervisorPssKb` | {'int': 6302} |
| `uaGovernorPssKb` | {'int': 6302} |
| `unrecognizedNodeProcesses` | {'int': 6302} |
| `unrecognizedNodePssKb` | {'int': 6302} |
| `webBotAuthPssKb` | {'int': 6302} |
| `windowRouterPssKb` | {'int': 6302} |
| `xfcePanelPssKb` | {'int': 6302} |
| `xvfbPssKb` | {'int': 6302} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1403} |
| `kind` | {'str': 1403} |
| `source` | {'str': 1403} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6302 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
