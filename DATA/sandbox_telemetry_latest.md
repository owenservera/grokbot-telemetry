# sandbox_telemetry_parse — 2026-12-22 09:21:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7436004 lines=16128
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7256 |
| `process_role_sample` | 7256 |
| `store_fuse_start` | 1604 |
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
| `chromeBrowserPssKb` | {'int': 7256} |
| `chromeGpuPssKb` | {'int': 7256} |
| `chromeOtherPssKb` | {'int': 7256} |
| `chromeProcesses` | {'int': 7256} |
| `chromeProfiles` | {'int': 7256} |
| `chromeRendererMaxPssKb` | {'int': 7256} |
| `chromeRendererPssKb` | {'int': 7256} |
| `chromeRenderers` | {'int': 7256} |
| `chromeTabs` | {'int': 7256} |
| `chromeTabsProbedProfiles` | {'int': 7256} |
| `chromeUtilityPssKb` | {'int': 7256} |
| `desktopPssKb` | {'int': 7256} |
| `hostPssKb` | {'int': 7256} |
| `kind` | {'str': 7256} |
| `memAvailableKb` | {'int': 7256} |
| `memTotalKb` | {'int': 7256} |
| `otherPssKb` | {'int': 7256} |
| `processes` | {'int': 7256} |
| `pssFallbackProcesses` | {'int': 7256} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7256} |
| `boundedLogPssKb` | {'int': 7256} |
| `boxNodeOtherPssKb` | {'int': 7256} |
| `cookiePersistPssKb` | {'int': 7256} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7256} |
| `execDaemonWindowProcesses` | {'int': 7256} |
| `execDaemonWindowPssKb` | {'int': 7256} |
| `kind` | {'str': 7256} |
| `playwrightServerPssKb` | {'int': 7256} |
| `playwrightWorkerPssKb` | {'int': 7256} |
| `sandHostPssKb` | {'int': 7256} |
| `sessionSyncPssKb` | {'int': 7256} |
| `supervisorPssKb` | {'int': 7256} |
| `uaGovernorPssKb` | {'int': 7256} |
| `unrecognizedNodeProcesses` | {'int': 7256} |
| `unrecognizedNodePssKb` | {'int': 7256} |
| `webBotAuthPssKb` | {'int': 7256} |
| `windowRouterPssKb` | {'int': 7256} |
| `xfcePanelPssKb` | {'int': 7256} |
| `xvfbPssKb` | {'int': 7256} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1604} |
| `kind` | {'str': 1604} |
| `source` | {'str': 1604} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7256 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
