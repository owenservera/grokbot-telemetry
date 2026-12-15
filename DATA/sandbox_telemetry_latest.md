# sandbox_telemetry_parse — 2026-12-15 23:03:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3050529 lines=6678
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2975 |
| `process_role_sample` | 2975 |
| `store_fuse_start` | 718 |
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
| `chromeBrowserPssKb` | {'int': 2975} |
| `chromeGpuPssKb` | {'int': 2975} |
| `chromeOtherPssKb` | {'int': 2975} |
| `chromeProcesses` | {'int': 2975} |
| `chromeProfiles` | {'int': 2975} |
| `chromeRendererMaxPssKb` | {'int': 2975} |
| `chromeRendererPssKb` | {'int': 2975} |
| `chromeRenderers` | {'int': 2975} |
| `chromeTabs` | {'int': 2975} |
| `chromeTabsProbedProfiles` | {'int': 2975} |
| `chromeUtilityPssKb` | {'int': 2975} |
| `desktopPssKb` | {'int': 2975} |
| `hostPssKb` | {'int': 2975} |
| `kind` | {'str': 2975} |
| `memAvailableKb` | {'int': 2975} |
| `memTotalKb` | {'int': 2975} |
| `otherPssKb` | {'int': 2975} |
| `processes` | {'int': 2975} |
| `pssFallbackProcesses` | {'int': 2975} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2975} |
| `boundedLogPssKb` | {'int': 2975} |
| `boxNodeOtherPssKb` | {'int': 2975} |
| `cookiePersistPssKb` | {'int': 2975} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2975} |
| `execDaemonWindowProcesses` | {'int': 2975} |
| `execDaemonWindowPssKb` | {'int': 2975} |
| `kind` | {'str': 2975} |
| `playwrightServerPssKb` | {'int': 2975} |
| `playwrightWorkerPssKb` | {'int': 2975} |
| `sandHostPssKb` | {'int': 2975} |
| `sessionSyncPssKb` | {'int': 2975} |
| `supervisorPssKb` | {'int': 2975} |
| `uaGovernorPssKb` | {'int': 2975} |
| `unrecognizedNodeProcesses` | {'int': 2975} |
| `unrecognizedNodePssKb` | {'int': 2975} |
| `webBotAuthPssKb` | {'int': 2975} |
| `windowRouterPssKb` | {'int': 2975} |
| `xfcePanelPssKb` | {'int': 2975} |
| `xvfbPssKb` | {'int': 2975} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 718} |
| `kind` | {'str': 718} |
| `source` | {'str': 718} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2975 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
