# sandbox_telemetry_parse — 2026-12-23 03:48:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8176034 lines=17739
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7975 |
| `process_role_sample` | 7975 |
| `store_fuse_start` | 1777 |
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
| `chromeBrowserPssKb` | {'int': 7975} |
| `chromeGpuPssKb` | {'int': 7975} |
| `chromeOtherPssKb` | {'int': 7975} |
| `chromeProcesses` | {'int': 7975} |
| `chromeProfiles` | {'int': 7975} |
| `chromeRendererMaxPssKb` | {'int': 7975} |
| `chromeRendererPssKb` | {'int': 7975} |
| `chromeRenderers` | {'int': 7975} |
| `chromeTabs` | {'int': 7975} |
| `chromeTabsProbedProfiles` | {'int': 7975} |
| `chromeUtilityPssKb` | {'int': 7975} |
| `desktopPssKb` | {'int': 7975} |
| `hostPssKb` | {'int': 7975} |
| `kind` | {'str': 7975} |
| `memAvailableKb` | {'int': 7975} |
| `memTotalKb` | {'int': 7975} |
| `otherPssKb` | {'int': 7975} |
| `processes` | {'int': 7975} |
| `pssFallbackProcesses` | {'int': 7975} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7975} |
| `boundedLogPssKb` | {'int': 7975} |
| `boxNodeOtherPssKb` | {'int': 7975} |
| `cookiePersistPssKb` | {'int': 7975} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7975} |
| `execDaemonWindowProcesses` | {'int': 7975} |
| `execDaemonWindowPssKb` | {'int': 7975} |
| `kind` | {'str': 7975} |
| `playwrightServerPssKb` | {'int': 7975} |
| `playwrightWorkerPssKb` | {'int': 7975} |
| `sandHostPssKb` | {'int': 7975} |
| `sessionSyncPssKb` | {'int': 7975} |
| `supervisorPssKb` | {'int': 7975} |
| `uaGovernorPssKb` | {'int': 7975} |
| `unrecognizedNodeProcesses` | {'int': 7975} |
| `unrecognizedNodePssKb` | {'int': 7975} |
| `webBotAuthPssKb` | {'int': 7975} |
| `windowRouterPssKb` | {'int': 7975} |
| `xfcePanelPssKb` | {'int': 7975} |
| `xvfbPssKb` | {'int': 7975} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1777} |
| `kind` | {'str': 1777} |
| `source` | {'str': 1777} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7975 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
