# sandbox_telemetry_parse — 2026-12-22 05:34:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7281752 lines=15790
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7106 |
| `process_role_sample` | 7106 |
| `store_fuse_start` | 1566 |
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
| `chromeBrowserPssKb` | {'int': 7106} |
| `chromeGpuPssKb` | {'int': 7106} |
| `chromeOtherPssKb` | {'int': 7106} |
| `chromeProcesses` | {'int': 7106} |
| `chromeProfiles` | {'int': 7106} |
| `chromeRendererMaxPssKb` | {'int': 7106} |
| `chromeRendererPssKb` | {'int': 7106} |
| `chromeRenderers` | {'int': 7106} |
| `chromeTabs` | {'int': 7106} |
| `chromeTabsProbedProfiles` | {'int': 7106} |
| `chromeUtilityPssKb` | {'int': 7106} |
| `desktopPssKb` | {'int': 7106} |
| `hostPssKb` | {'int': 7106} |
| `kind` | {'str': 7106} |
| `memAvailableKb` | {'int': 7106} |
| `memTotalKb` | {'int': 7106} |
| `otherPssKb` | {'int': 7106} |
| `processes` | {'int': 7106} |
| `pssFallbackProcesses` | {'int': 7106} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7106} |
| `boundedLogPssKb` | {'int': 7106} |
| `boxNodeOtherPssKb` | {'int': 7106} |
| `cookiePersistPssKb` | {'int': 7106} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7106} |
| `execDaemonWindowProcesses` | {'int': 7106} |
| `execDaemonWindowPssKb` | {'int': 7106} |
| `kind` | {'str': 7106} |
| `playwrightServerPssKb` | {'int': 7106} |
| `playwrightWorkerPssKb` | {'int': 7106} |
| `sandHostPssKb` | {'int': 7106} |
| `sessionSyncPssKb` | {'int': 7106} |
| `supervisorPssKb` | {'int': 7106} |
| `uaGovernorPssKb` | {'int': 7106} |
| `unrecognizedNodeProcesses` | {'int': 7106} |
| `unrecognizedNodePssKb` | {'int': 7106} |
| `webBotAuthPssKb` | {'int': 7106} |
| `windowRouterPssKb` | {'int': 7106} |
| `xfcePanelPssKb` | {'int': 7106} |
| `xvfbPssKb` | {'int': 7106} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1566} |
| `kind` | {'str': 1566} |
| `source` | {'str': 1566} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7106 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
