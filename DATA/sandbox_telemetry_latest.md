# sandbox_telemetry_parse — 2026-12-15 12:27:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2583352 lines=5672
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2520 |
| `process_role_sample` | 2520 |
| `store_fuse_start` | 624 |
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
| `chromeBrowserPssKb` | {'int': 2520} |
| `chromeGpuPssKb` | {'int': 2520} |
| `chromeOtherPssKb` | {'int': 2520} |
| `chromeProcesses` | {'int': 2520} |
| `chromeProfiles` | {'int': 2520} |
| `chromeRendererMaxPssKb` | {'int': 2520} |
| `chromeRendererPssKb` | {'int': 2520} |
| `chromeRenderers` | {'int': 2520} |
| `chromeTabs` | {'int': 2520} |
| `chromeTabsProbedProfiles` | {'int': 2520} |
| `chromeUtilityPssKb` | {'int': 2520} |
| `desktopPssKb` | {'int': 2520} |
| `hostPssKb` | {'int': 2520} |
| `kind` | {'str': 2520} |
| `memAvailableKb` | {'int': 2520} |
| `memTotalKb` | {'int': 2520} |
| `otherPssKb` | {'int': 2520} |
| `processes` | {'int': 2520} |
| `pssFallbackProcesses` | {'int': 2520} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2520} |
| `boundedLogPssKb` | {'int': 2520} |
| `boxNodeOtherPssKb` | {'int': 2520} |
| `cookiePersistPssKb` | {'int': 2520} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2520} |
| `execDaemonWindowProcesses` | {'int': 2520} |
| `execDaemonWindowPssKb` | {'int': 2520} |
| `kind` | {'str': 2520} |
| `playwrightServerPssKb` | {'int': 2520} |
| `playwrightWorkerPssKb` | {'int': 2520} |
| `sandHostPssKb` | {'int': 2520} |
| `sessionSyncPssKb` | {'int': 2520} |
| `supervisorPssKb` | {'int': 2520} |
| `uaGovernorPssKb` | {'int': 2520} |
| `unrecognizedNodeProcesses` | {'int': 2520} |
| `unrecognizedNodePssKb` | {'int': 2520} |
| `webBotAuthPssKb` | {'int': 2520} |
| `windowRouterPssKb` | {'int': 2520} |
| `xfcePanelPssKb` | {'int': 2520} |
| `xvfbPssKb` | {'int': 2520} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 624} |
| `kind` | {'str': 624} |
| `source` | {'str': 624} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2520 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
