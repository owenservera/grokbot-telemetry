# sandbox_telemetry_parse — 2026-12-15 10:01:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2475331 lines=5436
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2415 |
| `process_role_sample` | 2415 |
| `store_fuse_start` | 598 |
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
| `chromeBrowserPssKb` | {'int': 2415} |
| `chromeGpuPssKb` | {'int': 2415} |
| `chromeOtherPssKb` | {'int': 2415} |
| `chromeProcesses` | {'int': 2415} |
| `chromeProfiles` | {'int': 2415} |
| `chromeRendererMaxPssKb` | {'int': 2415} |
| `chromeRendererPssKb` | {'int': 2415} |
| `chromeRenderers` | {'int': 2415} |
| `chromeTabs` | {'int': 2415} |
| `chromeTabsProbedProfiles` | {'int': 2415} |
| `chromeUtilityPssKb` | {'int': 2415} |
| `desktopPssKb` | {'int': 2415} |
| `hostPssKb` | {'int': 2415} |
| `kind` | {'str': 2415} |
| `memAvailableKb` | {'int': 2415} |
| `memTotalKb` | {'int': 2415} |
| `otherPssKb` | {'int': 2415} |
| `processes` | {'int': 2415} |
| `pssFallbackProcesses` | {'int': 2415} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2415} |
| `boundedLogPssKb` | {'int': 2415} |
| `boxNodeOtherPssKb` | {'int': 2415} |
| `cookiePersistPssKb` | {'int': 2415} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2415} |
| `execDaemonWindowProcesses` | {'int': 2415} |
| `execDaemonWindowPssKb` | {'int': 2415} |
| `kind` | {'str': 2415} |
| `playwrightServerPssKb` | {'int': 2415} |
| `playwrightWorkerPssKb` | {'int': 2415} |
| `sandHostPssKb` | {'int': 2415} |
| `sessionSyncPssKb` | {'int': 2415} |
| `supervisorPssKb` | {'int': 2415} |
| `uaGovernorPssKb` | {'int': 2415} |
| `unrecognizedNodeProcesses` | {'int': 2415} |
| `unrecognizedNodePssKb` | {'int': 2415} |
| `webBotAuthPssKb` | {'int': 2415} |
| `windowRouterPssKb` | {'int': 2415} |
| `xfcePanelPssKb` | {'int': 2415} |
| `xvfbPssKb` | {'int': 2415} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 598} |
| `kind` | {'str': 598} |
| `source` | {'str': 598} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2415 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
