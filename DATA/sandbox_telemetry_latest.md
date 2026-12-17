# sandbox_telemetry_parse — 2026-12-17 11:22:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4683866 lines=10174
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4567 |
| `process_role_sample` | 4567 |
| `store_fuse_start` | 1030 |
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
| `chromeBrowserPssKb` | {'int': 4567} |
| `chromeGpuPssKb` | {'int': 4567} |
| `chromeOtherPssKb` | {'int': 4567} |
| `chromeProcesses` | {'int': 4567} |
| `chromeProfiles` | {'int': 4567} |
| `chromeRendererMaxPssKb` | {'int': 4567} |
| `chromeRendererPssKb` | {'int': 4567} |
| `chromeRenderers` | {'int': 4567} |
| `chromeTabs` | {'int': 4567} |
| `chromeTabsProbedProfiles` | {'int': 4567} |
| `chromeUtilityPssKb` | {'int': 4567} |
| `desktopPssKb` | {'int': 4567} |
| `hostPssKb` | {'int': 4567} |
| `kind` | {'str': 4567} |
| `memAvailableKb` | {'int': 4567} |
| `memTotalKb` | {'int': 4567} |
| `otherPssKb` | {'int': 4567} |
| `processes` | {'int': 4567} |
| `pssFallbackProcesses` | {'int': 4567} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4567} |
| `boundedLogPssKb` | {'int': 4567} |
| `boxNodeOtherPssKb` | {'int': 4567} |
| `cookiePersistPssKb` | {'int': 4567} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4567} |
| `execDaemonWindowProcesses` | {'int': 4567} |
| `execDaemonWindowPssKb` | {'int': 4567} |
| `kind` | {'str': 4567} |
| `playwrightServerPssKb` | {'int': 4567} |
| `playwrightWorkerPssKb` | {'int': 4567} |
| `sandHostPssKb` | {'int': 4567} |
| `sessionSyncPssKb` | {'int': 4567} |
| `supervisorPssKb` | {'int': 4567} |
| `uaGovernorPssKb` | {'int': 4567} |
| `unrecognizedNodeProcesses` | {'int': 4567} |
| `unrecognizedNodePssKb` | {'int': 4567} |
| `webBotAuthPssKb` | {'int': 4567} |
| `windowRouterPssKb` | {'int': 4567} |
| `xfcePanelPssKb` | {'int': 4567} |
| `xvfbPssKb` | {'int': 4567} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1030} |
| `kind` | {'str': 1030} |
| `source` | {'str': 1030} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4567 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
