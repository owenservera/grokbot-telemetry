# sandbox_telemetry_parse — 2026-12-22 22:25:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7952924 lines=17256
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7758 |
| `process_role_sample` | 7758 |
| `store_fuse_start` | 1728 |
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
| `chromeBrowserPssKb` | {'int': 7758} |
| `chromeGpuPssKb` | {'int': 7758} |
| `chromeOtherPssKb` | {'int': 7758} |
| `chromeProcesses` | {'int': 7758} |
| `chromeProfiles` | {'int': 7758} |
| `chromeRendererMaxPssKb` | {'int': 7758} |
| `chromeRendererPssKb` | {'int': 7758} |
| `chromeRenderers` | {'int': 7758} |
| `chromeTabs` | {'int': 7758} |
| `chromeTabsProbedProfiles` | {'int': 7758} |
| `chromeUtilityPssKb` | {'int': 7758} |
| `desktopPssKb` | {'int': 7758} |
| `hostPssKb` | {'int': 7758} |
| `kind` | {'str': 7758} |
| `memAvailableKb` | {'int': 7758} |
| `memTotalKb` | {'int': 7758} |
| `otherPssKb` | {'int': 7758} |
| `processes` | {'int': 7758} |
| `pssFallbackProcesses` | {'int': 7758} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7758} |
| `boundedLogPssKb` | {'int': 7758} |
| `boxNodeOtherPssKb` | {'int': 7758} |
| `cookiePersistPssKb` | {'int': 7758} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7758} |
| `execDaemonWindowProcesses` | {'int': 7758} |
| `execDaemonWindowPssKb` | {'int': 7758} |
| `kind` | {'str': 7758} |
| `playwrightServerPssKb` | {'int': 7758} |
| `playwrightWorkerPssKb` | {'int': 7758} |
| `sandHostPssKb` | {'int': 7758} |
| `sessionSyncPssKb` | {'int': 7758} |
| `supervisorPssKb` | {'int': 7758} |
| `uaGovernorPssKb` | {'int': 7758} |
| `unrecognizedNodeProcesses` | {'int': 7758} |
| `unrecognizedNodePssKb` | {'int': 7758} |
| `webBotAuthPssKb` | {'int': 7758} |
| `windowRouterPssKb` | {'int': 7758} |
| `xfcePanelPssKb` | {'int': 7758} |
| `xvfbPssKb` | {'int': 7758} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1728} |
| `kind` | {'str': 1728} |
| `source` | {'str': 1728} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7758 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
