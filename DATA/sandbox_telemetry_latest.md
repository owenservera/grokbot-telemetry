# sandbox_telemetry_parse — 2026-12-15 08:11:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2404135 lines=5278
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2346 |
| `process_role_sample` | 2346 |
| `store_fuse_start` | 578 |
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
| `chromeBrowserPssKb` | {'int': 2346} |
| `chromeGpuPssKb` | {'int': 2346} |
| `chromeOtherPssKb` | {'int': 2346} |
| `chromeProcesses` | {'int': 2346} |
| `chromeProfiles` | {'int': 2346} |
| `chromeRendererMaxPssKb` | {'int': 2346} |
| `chromeRendererPssKb` | {'int': 2346} |
| `chromeRenderers` | {'int': 2346} |
| `chromeTabs` | {'int': 2346} |
| `chromeTabsProbedProfiles` | {'int': 2346} |
| `chromeUtilityPssKb` | {'int': 2346} |
| `desktopPssKb` | {'int': 2346} |
| `hostPssKb` | {'int': 2346} |
| `kind` | {'str': 2346} |
| `memAvailableKb` | {'int': 2346} |
| `memTotalKb` | {'int': 2346} |
| `otherPssKb` | {'int': 2346} |
| `processes` | {'int': 2346} |
| `pssFallbackProcesses` | {'int': 2346} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2346} |
| `boundedLogPssKb` | {'int': 2346} |
| `boxNodeOtherPssKb` | {'int': 2346} |
| `cookiePersistPssKb` | {'int': 2346} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2346} |
| `execDaemonWindowProcesses` | {'int': 2346} |
| `execDaemonWindowPssKb` | {'int': 2346} |
| `kind` | {'str': 2346} |
| `playwrightServerPssKb` | {'int': 2346} |
| `playwrightWorkerPssKb` | {'int': 2346} |
| `sandHostPssKb` | {'int': 2346} |
| `sessionSyncPssKb` | {'int': 2346} |
| `supervisorPssKb` | {'int': 2346} |
| `uaGovernorPssKb` | {'int': 2346} |
| `unrecognizedNodeProcesses` | {'int': 2346} |
| `unrecognizedNodePssKb` | {'int': 2346} |
| `webBotAuthPssKb` | {'int': 2346} |
| `windowRouterPssKb` | {'int': 2346} |
| `xfcePanelPssKb` | {'int': 2346} |
| `xvfbPssKb` | {'int': 2346} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 578} |
| `kind` | {'str': 578} |
| `source` | {'str': 578} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2346 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
