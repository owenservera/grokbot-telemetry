# sandbox_telemetry_parse — 2026-12-17 00:53:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4203669 lines=9145
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4099 |
| `process_role_sample` | 4099 |
| `store_fuse_start` | 937 |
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
| `chromeBrowserPssKb` | {'int': 4099} |
| `chromeGpuPssKb` | {'int': 4099} |
| `chromeOtherPssKb` | {'int': 4099} |
| `chromeProcesses` | {'int': 4099} |
| `chromeProfiles` | {'int': 4099} |
| `chromeRendererMaxPssKb` | {'int': 4099} |
| `chromeRendererPssKb` | {'int': 4099} |
| `chromeRenderers` | {'int': 4099} |
| `chromeTabs` | {'int': 4099} |
| `chromeTabsProbedProfiles` | {'int': 4099} |
| `chromeUtilityPssKb` | {'int': 4099} |
| `desktopPssKb` | {'int': 4099} |
| `hostPssKb` | {'int': 4099} |
| `kind` | {'str': 4099} |
| `memAvailableKb` | {'int': 4099} |
| `memTotalKb` | {'int': 4099} |
| `otherPssKb` | {'int': 4099} |
| `processes` | {'int': 4099} |
| `pssFallbackProcesses` | {'int': 4099} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4099} |
| `boundedLogPssKb` | {'int': 4099} |
| `boxNodeOtherPssKb` | {'int': 4099} |
| `cookiePersistPssKb` | {'int': 4099} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4099} |
| `execDaemonWindowProcesses` | {'int': 4099} |
| `execDaemonWindowPssKb` | {'int': 4099} |
| `kind` | {'str': 4099} |
| `playwrightServerPssKb` | {'int': 4099} |
| `playwrightWorkerPssKb` | {'int': 4099} |
| `sandHostPssKb` | {'int': 4099} |
| `sessionSyncPssKb` | {'int': 4099} |
| `supervisorPssKb` | {'int': 4099} |
| `uaGovernorPssKb` | {'int': 4099} |
| `unrecognizedNodeProcesses` | {'int': 4099} |
| `unrecognizedNodePssKb` | {'int': 4099} |
| `webBotAuthPssKb` | {'int': 4099} |
| `windowRouterPssKb` | {'int': 4099} |
| `xfcePanelPssKb` | {'int': 4099} |
| `xvfbPssKb` | {'int': 4099} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 937} |
| `kind` | {'str': 937} |
| `source` | {'str': 937} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4099 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
