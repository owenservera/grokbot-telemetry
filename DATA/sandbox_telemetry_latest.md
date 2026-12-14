# sandbox_telemetry_parse — 2026-12-14 14:24:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1642111 lines=3630
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1604 |
| `process_role_sample` | 1604 |
| `store_fuse_start` | 414 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1604} |
| `chromeGpuPssKb` | {'int': 1604} |
| `chromeOtherPssKb` | {'int': 1604} |
| `chromeProcesses` | {'int': 1604} |
| `chromeProfiles` | {'int': 1604} |
| `chromeRendererMaxPssKb` | {'int': 1604} |
| `chromeRendererPssKb` | {'int': 1604} |
| `chromeRenderers` | {'int': 1604} |
| `chromeTabs` | {'int': 1604} |
| `chromeTabsProbedProfiles` | {'int': 1604} |
| `chromeUtilityPssKb` | {'int': 1604} |
| `desktopPssKb` | {'int': 1604} |
| `hostPssKb` | {'int': 1604} |
| `kind` | {'str': 1604} |
| `memAvailableKb` | {'int': 1604} |
| `memTotalKb` | {'int': 1604} |
| `otherPssKb` | {'int': 1604} |
| `processes` | {'int': 1604} |
| `pssFallbackProcesses` | {'int': 1604} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1604} |
| `boundedLogPssKb` | {'int': 1604} |
| `boxNodeOtherPssKb` | {'int': 1604} |
| `cookiePersistPssKb` | {'int': 1604} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1604} |
| `execDaemonWindowProcesses` | {'int': 1604} |
| `execDaemonWindowPssKb` | {'int': 1604} |
| `kind` | {'str': 1604} |
| `playwrightServerPssKb` | {'int': 1604} |
| `playwrightWorkerPssKb` | {'int': 1604} |
| `sandHostPssKb` | {'int': 1604} |
| `sessionSyncPssKb` | {'int': 1604} |
| `supervisorPssKb` | {'int': 1604} |
| `uaGovernorPssKb` | {'int': 1604} |
| `unrecognizedNodeProcesses` | {'int': 1604} |
| `unrecognizedNodePssKb` | {'int': 1604} |
| `webBotAuthPssKb` | {'int': 1604} |
| `windowRouterPssKb` | {'int': 1604} |
| `xfcePanelPssKb` | {'int': 1604} |
| `xvfbPssKb` | {'int': 1604} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 414} |
| `kind` | {'str': 414} |
| `source` | {'str': 414} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1604 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
