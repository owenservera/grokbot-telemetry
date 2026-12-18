# sandbox_telemetry_parse — 2026-12-18 09:58:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5693857 lines=12348
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5553 |
| `process_role_sample` | 5553 |
| `store_fuse_start` | 1232 |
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
| `chromeBrowserPssKb` | {'int': 5553} |
| `chromeGpuPssKb` | {'int': 5553} |
| `chromeOtherPssKb` | {'int': 5553} |
| `chromeProcesses` | {'int': 5553} |
| `chromeProfiles` | {'int': 5553} |
| `chromeRendererMaxPssKb` | {'int': 5553} |
| `chromeRendererPssKb` | {'int': 5553} |
| `chromeRenderers` | {'int': 5553} |
| `chromeTabs` | {'int': 5553} |
| `chromeTabsProbedProfiles` | {'int': 5553} |
| `chromeUtilityPssKb` | {'int': 5553} |
| `desktopPssKb` | {'int': 5553} |
| `hostPssKb` | {'int': 5553} |
| `kind` | {'str': 5553} |
| `memAvailableKb` | {'int': 5553} |
| `memTotalKb` | {'int': 5553} |
| `otherPssKb` | {'int': 5553} |
| `processes` | {'int': 5553} |
| `pssFallbackProcesses` | {'int': 5553} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5553} |
| `boundedLogPssKb` | {'int': 5553} |
| `boxNodeOtherPssKb` | {'int': 5553} |
| `cookiePersistPssKb` | {'int': 5553} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5553} |
| `execDaemonWindowProcesses` | {'int': 5553} |
| `execDaemonWindowPssKb` | {'int': 5553} |
| `kind` | {'str': 5553} |
| `playwrightServerPssKb` | {'int': 5553} |
| `playwrightWorkerPssKb` | {'int': 5553} |
| `sandHostPssKb` | {'int': 5553} |
| `sessionSyncPssKb` | {'int': 5553} |
| `supervisorPssKb` | {'int': 5553} |
| `uaGovernorPssKb` | {'int': 5553} |
| `unrecognizedNodeProcesses` | {'int': 5553} |
| `unrecognizedNodePssKb` | {'int': 5553} |
| `webBotAuthPssKb` | {'int': 5553} |
| `windowRouterPssKb` | {'int': 5553} |
| `xfcePanelPssKb` | {'int': 5553} |
| `xvfbPssKb` | {'int': 5553} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1232} |
| `kind` | {'str': 1232} |
| `source` | {'str': 1232} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5553 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
