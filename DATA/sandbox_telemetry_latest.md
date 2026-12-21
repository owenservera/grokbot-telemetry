# sandbox_telemetry_parse — 2026-12-21 18:12:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6790360 lines=14726
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6625 |
| `process_role_sample` | 6625 |
| `store_fuse_start` | 1464 |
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
| `chromeBrowserPssKb` | {'int': 6625} |
| `chromeGpuPssKb` | {'int': 6625} |
| `chromeOtherPssKb` | {'int': 6625} |
| `chromeProcesses` | {'int': 6625} |
| `chromeProfiles` | {'int': 6625} |
| `chromeRendererMaxPssKb` | {'int': 6625} |
| `chromeRendererPssKb` | {'int': 6625} |
| `chromeRenderers` | {'int': 6625} |
| `chromeTabs` | {'int': 6625} |
| `chromeTabsProbedProfiles` | {'int': 6625} |
| `chromeUtilityPssKb` | {'int': 6625} |
| `desktopPssKb` | {'int': 6625} |
| `hostPssKb` | {'int': 6625} |
| `kind` | {'str': 6625} |
| `memAvailableKb` | {'int': 6625} |
| `memTotalKb` | {'int': 6625} |
| `otherPssKb` | {'int': 6625} |
| `processes` | {'int': 6625} |
| `pssFallbackProcesses` | {'int': 6625} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6625} |
| `boundedLogPssKb` | {'int': 6625} |
| `boxNodeOtherPssKb` | {'int': 6625} |
| `cookiePersistPssKb` | {'int': 6625} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6625} |
| `execDaemonWindowProcesses` | {'int': 6625} |
| `execDaemonWindowPssKb` | {'int': 6625} |
| `kind` | {'str': 6625} |
| `playwrightServerPssKb` | {'int': 6625} |
| `playwrightWorkerPssKb` | {'int': 6625} |
| `sandHostPssKb` | {'int': 6625} |
| `sessionSyncPssKb` | {'int': 6625} |
| `supervisorPssKb` | {'int': 6625} |
| `uaGovernorPssKb` | {'int': 6625} |
| `unrecognizedNodeProcesses` | {'int': 6625} |
| `unrecognizedNodePssKb` | {'int': 6625} |
| `webBotAuthPssKb` | {'int': 6625} |
| `windowRouterPssKb` | {'int': 6625} |
| `xfcePanelPssKb` | {'int': 6625} |
| `xvfbPssKb` | {'int': 6625} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1464} |
| `kind` | {'str': 1464} |
| `source` | {'str': 1464} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6625 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
