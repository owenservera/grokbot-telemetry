# sandbox_telemetry_parse — 2026-12-15 20:32:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2933890 lines=6432
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2861 |
| `process_role_sample` | 2861 |
| `store_fuse_start` | 700 |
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
| `chromeBrowserPssKb` | {'int': 2861} |
| `chromeGpuPssKb` | {'int': 2861} |
| `chromeOtherPssKb` | {'int': 2861} |
| `chromeProcesses` | {'int': 2861} |
| `chromeProfiles` | {'int': 2861} |
| `chromeRendererMaxPssKb` | {'int': 2861} |
| `chromeRendererPssKb` | {'int': 2861} |
| `chromeRenderers` | {'int': 2861} |
| `chromeTabs` | {'int': 2861} |
| `chromeTabsProbedProfiles` | {'int': 2861} |
| `chromeUtilityPssKb` | {'int': 2861} |
| `desktopPssKb` | {'int': 2861} |
| `hostPssKb` | {'int': 2861} |
| `kind` | {'str': 2861} |
| `memAvailableKb` | {'int': 2861} |
| `memTotalKb` | {'int': 2861} |
| `otherPssKb` | {'int': 2861} |
| `processes` | {'int': 2861} |
| `pssFallbackProcesses` | {'int': 2861} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2861} |
| `boundedLogPssKb` | {'int': 2861} |
| `boxNodeOtherPssKb` | {'int': 2861} |
| `cookiePersistPssKb` | {'int': 2861} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2861} |
| `execDaemonWindowProcesses` | {'int': 2861} |
| `execDaemonWindowPssKb` | {'int': 2861} |
| `kind` | {'str': 2861} |
| `playwrightServerPssKb` | {'int': 2861} |
| `playwrightWorkerPssKb` | {'int': 2861} |
| `sandHostPssKb` | {'int': 2861} |
| `sessionSyncPssKb` | {'int': 2861} |
| `supervisorPssKb` | {'int': 2861} |
| `uaGovernorPssKb` | {'int': 2861} |
| `unrecognizedNodeProcesses` | {'int': 2861} |
| `unrecognizedNodePssKb` | {'int': 2861} |
| `webBotAuthPssKb` | {'int': 2861} |
| `windowRouterPssKb` | {'int': 2861} |
| `xfcePanelPssKb` | {'int': 2861} |
| `xvfbPssKb` | {'int': 2861} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 700} |
| `kind` | {'str': 700} |
| `source` | {'str': 700} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2861 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
