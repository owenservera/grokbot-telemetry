# sandbox_telemetry_parse — 2026-12-14 17:18:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1769362 lines=3903
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1728 |
| `process_role_sample` | 1728 |
| `store_fuse_start` | 439 |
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
| `chromeBrowserPssKb` | {'int': 1728} |
| `chromeGpuPssKb` | {'int': 1728} |
| `chromeOtherPssKb` | {'int': 1728} |
| `chromeProcesses` | {'int': 1728} |
| `chromeProfiles` | {'int': 1728} |
| `chromeRendererMaxPssKb` | {'int': 1728} |
| `chromeRendererPssKb` | {'int': 1728} |
| `chromeRenderers` | {'int': 1728} |
| `chromeTabs` | {'int': 1728} |
| `chromeTabsProbedProfiles` | {'int': 1728} |
| `chromeUtilityPssKb` | {'int': 1728} |
| `desktopPssKb` | {'int': 1728} |
| `hostPssKb` | {'int': 1728} |
| `kind` | {'str': 1728} |
| `memAvailableKb` | {'int': 1728} |
| `memTotalKb` | {'int': 1728} |
| `otherPssKb` | {'int': 1728} |
| `processes` | {'int': 1728} |
| `pssFallbackProcesses` | {'int': 1728} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1728} |
| `boundedLogPssKb` | {'int': 1728} |
| `boxNodeOtherPssKb` | {'int': 1728} |
| `cookiePersistPssKb` | {'int': 1728} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1728} |
| `execDaemonWindowProcesses` | {'int': 1728} |
| `execDaemonWindowPssKb` | {'int': 1728} |
| `kind` | {'str': 1728} |
| `playwrightServerPssKb` | {'int': 1728} |
| `playwrightWorkerPssKb` | {'int': 1728} |
| `sandHostPssKb` | {'int': 1728} |
| `sessionSyncPssKb` | {'int': 1728} |
| `supervisorPssKb` | {'int': 1728} |
| `uaGovernorPssKb` | {'int': 1728} |
| `unrecognizedNodeProcesses` | {'int': 1728} |
| `unrecognizedNodePssKb` | {'int': 1728} |
| `webBotAuthPssKb` | {'int': 1728} |
| `windowRouterPssKb` | {'int': 1728} |
| `xfcePanelPssKb` | {'int': 1728} |
| `xvfbPssKb` | {'int': 1728} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 439} |
| `kind` | {'str': 439} |
| `source` | {'str': 439} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1728 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
