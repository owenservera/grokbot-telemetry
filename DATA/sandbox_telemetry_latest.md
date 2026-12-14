# sandbox_telemetry_parse — 2026-12-14 22:04:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1964919 lines=4331
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1918 |
| `process_role_sample` | 1918 |
| `store_fuse_start` | 487 |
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
| `chromeBrowserPssKb` | {'int': 1918} |
| `chromeGpuPssKb` | {'int': 1918} |
| `chromeOtherPssKb` | {'int': 1918} |
| `chromeProcesses` | {'int': 1918} |
| `chromeProfiles` | {'int': 1918} |
| `chromeRendererMaxPssKb` | {'int': 1918} |
| `chromeRendererPssKb` | {'int': 1918} |
| `chromeRenderers` | {'int': 1918} |
| `chromeTabs` | {'int': 1918} |
| `chromeTabsProbedProfiles` | {'int': 1918} |
| `chromeUtilityPssKb` | {'int': 1918} |
| `desktopPssKb` | {'int': 1918} |
| `hostPssKb` | {'int': 1918} |
| `kind` | {'str': 1918} |
| `memAvailableKb` | {'int': 1918} |
| `memTotalKb` | {'int': 1918} |
| `otherPssKb` | {'int': 1918} |
| `processes` | {'int': 1918} |
| `pssFallbackProcesses` | {'int': 1918} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1918} |
| `boundedLogPssKb` | {'int': 1918} |
| `boxNodeOtherPssKb` | {'int': 1918} |
| `cookiePersistPssKb` | {'int': 1918} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1918} |
| `execDaemonWindowProcesses` | {'int': 1918} |
| `execDaemonWindowPssKb` | {'int': 1918} |
| `kind` | {'str': 1918} |
| `playwrightServerPssKb` | {'int': 1918} |
| `playwrightWorkerPssKb` | {'int': 1918} |
| `sandHostPssKb` | {'int': 1918} |
| `sessionSyncPssKb` | {'int': 1918} |
| `supervisorPssKb` | {'int': 1918} |
| `uaGovernorPssKb` | {'int': 1918} |
| `unrecognizedNodeProcesses` | {'int': 1918} |
| `unrecognizedNodePssKb` | {'int': 1918} |
| `webBotAuthPssKb` | {'int': 1918} |
| `windowRouterPssKb` | {'int': 1918} |
| `xfcePanelPssKb` | {'int': 1918} |
| `xvfbPssKb` | {'int': 1918} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 487} |
| `kind` | {'str': 487} |
| `source` | {'str': 487} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1918 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
