# sandbox_telemetry_parse — 2026-12-19 02:18:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6372286 lines=13826
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6216 |
| `process_role_sample` | 6216 |
| `store_fuse_start` | 1384 |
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
| `chromeBrowserPssKb` | {'int': 6216} |
| `chromeGpuPssKb` | {'int': 6216} |
| `chromeOtherPssKb` | {'int': 6216} |
| `chromeProcesses` | {'int': 6216} |
| `chromeProfiles` | {'int': 6216} |
| `chromeRendererMaxPssKb` | {'int': 6216} |
| `chromeRendererPssKb` | {'int': 6216} |
| `chromeRenderers` | {'int': 6216} |
| `chromeTabs` | {'int': 6216} |
| `chromeTabsProbedProfiles` | {'int': 6216} |
| `chromeUtilityPssKb` | {'int': 6216} |
| `desktopPssKb` | {'int': 6216} |
| `hostPssKb` | {'int': 6216} |
| `kind` | {'str': 6216} |
| `memAvailableKb` | {'int': 6216} |
| `memTotalKb` | {'int': 6216} |
| `otherPssKb` | {'int': 6216} |
| `processes` | {'int': 6216} |
| `pssFallbackProcesses` | {'int': 6216} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6216} |
| `boundedLogPssKb` | {'int': 6216} |
| `boxNodeOtherPssKb` | {'int': 6216} |
| `cookiePersistPssKb` | {'int': 6216} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6216} |
| `execDaemonWindowProcesses` | {'int': 6216} |
| `execDaemonWindowPssKb` | {'int': 6216} |
| `kind` | {'str': 6216} |
| `playwrightServerPssKb` | {'int': 6216} |
| `playwrightWorkerPssKb` | {'int': 6216} |
| `sandHostPssKb` | {'int': 6216} |
| `sessionSyncPssKb` | {'int': 6216} |
| `supervisorPssKb` | {'int': 6216} |
| `uaGovernorPssKb` | {'int': 6216} |
| `unrecognizedNodeProcesses` | {'int': 6216} |
| `unrecognizedNodePssKb` | {'int': 6216} |
| `webBotAuthPssKb` | {'int': 6216} |
| `windowRouterPssKb` | {'int': 6216} |
| `xfcePanelPssKb` | {'int': 6216} |
| `xvfbPssKb` | {'int': 6216} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1384} |
| `kind` | {'str': 1384} |
| `source` | {'str': 1384} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6216 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
