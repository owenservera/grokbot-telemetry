# sandbox_telemetry_parse — 2026-12-17 02:53:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4288163 lines=9330
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4181 |
| `process_role_sample` | 4181 |
| `store_fuse_start` | 958 |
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
| `chromeBrowserPssKb` | {'int': 4181} |
| `chromeGpuPssKb` | {'int': 4181} |
| `chromeOtherPssKb` | {'int': 4181} |
| `chromeProcesses` | {'int': 4181} |
| `chromeProfiles` | {'int': 4181} |
| `chromeRendererMaxPssKb` | {'int': 4181} |
| `chromeRendererPssKb` | {'int': 4181} |
| `chromeRenderers` | {'int': 4181} |
| `chromeTabs` | {'int': 4181} |
| `chromeTabsProbedProfiles` | {'int': 4181} |
| `chromeUtilityPssKb` | {'int': 4181} |
| `desktopPssKb` | {'int': 4181} |
| `hostPssKb` | {'int': 4181} |
| `kind` | {'str': 4181} |
| `memAvailableKb` | {'int': 4181} |
| `memTotalKb` | {'int': 4181} |
| `otherPssKb` | {'int': 4181} |
| `processes` | {'int': 4181} |
| `pssFallbackProcesses` | {'int': 4181} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4181} |
| `boundedLogPssKb` | {'int': 4181} |
| `boxNodeOtherPssKb` | {'int': 4181} |
| `cookiePersistPssKb` | {'int': 4181} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4181} |
| `execDaemonWindowProcesses` | {'int': 4181} |
| `execDaemonWindowPssKb` | {'int': 4181} |
| `kind` | {'str': 4181} |
| `playwrightServerPssKb` | {'int': 4181} |
| `playwrightWorkerPssKb` | {'int': 4181} |
| `sandHostPssKb` | {'int': 4181} |
| `sessionSyncPssKb` | {'int': 4181} |
| `supervisorPssKb` | {'int': 4181} |
| `uaGovernorPssKb` | {'int': 4181} |
| `unrecognizedNodeProcesses` | {'int': 4181} |
| `unrecognizedNodePssKb` | {'int': 4181} |
| `webBotAuthPssKb` | {'int': 4181} |
| `windowRouterPssKb` | {'int': 4181} |
| `xfcePanelPssKb` | {'int': 4181} |
| `xvfbPssKb` | {'int': 4181} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 958} |
| `kind` | {'str': 958} |
| `source` | {'str': 958} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4181 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
