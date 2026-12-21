# sandbox_telemetry_parse — 2026-12-21 16:16:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6700733 lines=14537
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6537 |
| `process_role_sample` | 6537 |
| `store_fuse_start` | 1451 |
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
| `chromeBrowserPssKb` | {'int': 6537} |
| `chromeGpuPssKb` | {'int': 6537} |
| `chromeOtherPssKb` | {'int': 6537} |
| `chromeProcesses` | {'int': 6537} |
| `chromeProfiles` | {'int': 6537} |
| `chromeRendererMaxPssKb` | {'int': 6537} |
| `chromeRendererPssKb` | {'int': 6537} |
| `chromeRenderers` | {'int': 6537} |
| `chromeTabs` | {'int': 6537} |
| `chromeTabsProbedProfiles` | {'int': 6537} |
| `chromeUtilityPssKb` | {'int': 6537} |
| `desktopPssKb` | {'int': 6537} |
| `hostPssKb` | {'int': 6537} |
| `kind` | {'str': 6537} |
| `memAvailableKb` | {'int': 6537} |
| `memTotalKb` | {'int': 6537} |
| `otherPssKb` | {'int': 6537} |
| `processes` | {'int': 6537} |
| `pssFallbackProcesses` | {'int': 6537} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6537} |
| `boundedLogPssKb` | {'int': 6537} |
| `boxNodeOtherPssKb` | {'int': 6537} |
| `cookiePersistPssKb` | {'int': 6537} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6537} |
| `execDaemonWindowProcesses` | {'int': 6537} |
| `execDaemonWindowPssKb` | {'int': 6537} |
| `kind` | {'str': 6537} |
| `playwrightServerPssKb` | {'int': 6537} |
| `playwrightWorkerPssKb` | {'int': 6537} |
| `sandHostPssKb` | {'int': 6537} |
| `sessionSyncPssKb` | {'int': 6537} |
| `supervisorPssKb` | {'int': 6537} |
| `uaGovernorPssKb` | {'int': 6537} |
| `unrecognizedNodeProcesses` | {'int': 6537} |
| `unrecognizedNodePssKb` | {'int': 6537} |
| `webBotAuthPssKb` | {'int': 6537} |
| `windowRouterPssKb` | {'int': 6537} |
| `xfcePanelPssKb` | {'int': 6537} |
| `xvfbPssKb` | {'int': 6537} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1451} |
| `kind` | {'str': 1451} |
| `source` | {'str': 1451} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6537 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
