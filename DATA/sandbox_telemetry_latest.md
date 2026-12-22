# sandbox_telemetry_parse — 2026-12-22 20:47:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7892940 lines=17122
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7700 |
| `process_role_sample` | 7700 |
| `store_fuse_start` | 1710 |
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
| `chromeBrowserPssKb` | {'int': 7700} |
| `chromeGpuPssKb` | {'int': 7700} |
| `chromeOtherPssKb` | {'int': 7700} |
| `chromeProcesses` | {'int': 7700} |
| `chromeProfiles` | {'int': 7700} |
| `chromeRendererMaxPssKb` | {'int': 7700} |
| `chromeRendererPssKb` | {'int': 7700} |
| `chromeRenderers` | {'int': 7700} |
| `chromeTabs` | {'int': 7700} |
| `chromeTabsProbedProfiles` | {'int': 7700} |
| `chromeUtilityPssKb` | {'int': 7700} |
| `desktopPssKb` | {'int': 7700} |
| `hostPssKb` | {'int': 7700} |
| `kind` | {'str': 7700} |
| `memAvailableKb` | {'int': 7700} |
| `memTotalKb` | {'int': 7700} |
| `otherPssKb` | {'int': 7700} |
| `processes` | {'int': 7700} |
| `pssFallbackProcesses` | {'int': 7700} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7700} |
| `boundedLogPssKb` | {'int': 7700} |
| `boxNodeOtherPssKb` | {'int': 7700} |
| `cookiePersistPssKb` | {'int': 7700} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7700} |
| `execDaemonWindowProcesses` | {'int': 7700} |
| `execDaemonWindowPssKb` | {'int': 7700} |
| `kind` | {'str': 7700} |
| `playwrightServerPssKb` | {'int': 7700} |
| `playwrightWorkerPssKb` | {'int': 7700} |
| `sandHostPssKb` | {'int': 7700} |
| `sessionSyncPssKb` | {'int': 7700} |
| `supervisorPssKb` | {'int': 7700} |
| `uaGovernorPssKb` | {'int': 7700} |
| `unrecognizedNodeProcesses` | {'int': 7700} |
| `unrecognizedNodePssKb` | {'int': 7700} |
| `webBotAuthPssKb` | {'int': 7700} |
| `windowRouterPssKb` | {'int': 7700} |
| `xfcePanelPssKb` | {'int': 7700} |
| `xvfbPssKb` | {'int': 7700} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1710} |
| `kind` | {'str': 1710} |
| `source` | {'str': 1710} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7700 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
