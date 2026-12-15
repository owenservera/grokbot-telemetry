# sandbox_telemetry_parse — 2026-12-15 22:57:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3046410 lines=6669
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2971 |
| `process_role_sample` | 2971 |
| `store_fuse_start` | 717 |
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
| `chromeBrowserPssKb` | {'int': 2971} |
| `chromeGpuPssKb` | {'int': 2971} |
| `chromeOtherPssKb` | {'int': 2971} |
| `chromeProcesses` | {'int': 2971} |
| `chromeProfiles` | {'int': 2971} |
| `chromeRendererMaxPssKb` | {'int': 2971} |
| `chromeRendererPssKb` | {'int': 2971} |
| `chromeRenderers` | {'int': 2971} |
| `chromeTabs` | {'int': 2971} |
| `chromeTabsProbedProfiles` | {'int': 2971} |
| `chromeUtilityPssKb` | {'int': 2971} |
| `desktopPssKb` | {'int': 2971} |
| `hostPssKb` | {'int': 2971} |
| `kind` | {'str': 2971} |
| `memAvailableKb` | {'int': 2971} |
| `memTotalKb` | {'int': 2971} |
| `otherPssKb` | {'int': 2971} |
| `processes` | {'int': 2971} |
| `pssFallbackProcesses` | {'int': 2971} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2971} |
| `boundedLogPssKb` | {'int': 2971} |
| `boxNodeOtherPssKb` | {'int': 2971} |
| `cookiePersistPssKb` | {'int': 2971} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2971} |
| `execDaemonWindowProcesses` | {'int': 2971} |
| `execDaemonWindowPssKb` | {'int': 2971} |
| `kind` | {'str': 2971} |
| `playwrightServerPssKb` | {'int': 2971} |
| `playwrightWorkerPssKb` | {'int': 2971} |
| `sandHostPssKb` | {'int': 2971} |
| `sessionSyncPssKb` | {'int': 2971} |
| `supervisorPssKb` | {'int': 2971} |
| `uaGovernorPssKb` | {'int': 2971} |
| `unrecognizedNodeProcesses` | {'int': 2971} |
| `unrecognizedNodePssKb` | {'int': 2971} |
| `webBotAuthPssKb` | {'int': 2971} |
| `windowRouterPssKb` | {'int': 2971} |
| `xfcePanelPssKb` | {'int': 2971} |
| `xvfbPssKb` | {'int': 2971} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 717} |
| `kind` | {'str': 717} |
| `source` | {'str': 717} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2971 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
