# sandbox_telemetry_parse — 2026-12-22 03:10:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7178531 lines=15566
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7005 |
| `process_role_sample` | 7005 |
| `store_fuse_start` | 1544 |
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
| `chromeBrowserPssKb` | {'int': 7005} |
| `chromeGpuPssKb` | {'int': 7005} |
| `chromeOtherPssKb` | {'int': 7005} |
| `chromeProcesses` | {'int': 7005} |
| `chromeProfiles` | {'int': 7005} |
| `chromeRendererMaxPssKb` | {'int': 7005} |
| `chromeRendererPssKb` | {'int': 7005} |
| `chromeRenderers` | {'int': 7005} |
| `chromeTabs` | {'int': 7005} |
| `chromeTabsProbedProfiles` | {'int': 7005} |
| `chromeUtilityPssKb` | {'int': 7005} |
| `desktopPssKb` | {'int': 7005} |
| `hostPssKb` | {'int': 7005} |
| `kind` | {'str': 7005} |
| `memAvailableKb` | {'int': 7005} |
| `memTotalKb` | {'int': 7005} |
| `otherPssKb` | {'int': 7005} |
| `processes` | {'int': 7005} |
| `pssFallbackProcesses` | {'int': 7005} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7005} |
| `boundedLogPssKb` | {'int': 7005} |
| `boxNodeOtherPssKb` | {'int': 7005} |
| `cookiePersistPssKb` | {'int': 7005} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7005} |
| `execDaemonWindowProcesses` | {'int': 7005} |
| `execDaemonWindowPssKb` | {'int': 7005} |
| `kind` | {'str': 7005} |
| `playwrightServerPssKb` | {'int': 7005} |
| `playwrightWorkerPssKb` | {'int': 7005} |
| `sandHostPssKb` | {'int': 7005} |
| `sessionSyncPssKb` | {'int': 7005} |
| `supervisorPssKb` | {'int': 7005} |
| `uaGovernorPssKb` | {'int': 7005} |
| `unrecognizedNodeProcesses` | {'int': 7005} |
| `unrecognizedNodePssKb` | {'int': 7005} |
| `webBotAuthPssKb` | {'int': 7005} |
| `windowRouterPssKb` | {'int': 7005} |
| `xfcePanelPssKb` | {'int': 7005} |
| `xvfbPssKb` | {'int': 7005} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1544} |
| `kind` | {'str': 1544} |
| `source` | {'str': 1544} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7005 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
