# sandbox_telemetry_parse — 2026-12-22 03:18:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7182629 lines=15575
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7009 |
| `process_role_sample` | 7009 |
| `store_fuse_start` | 1545 |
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
| `chromeBrowserPssKb` | {'int': 7009} |
| `chromeGpuPssKb` | {'int': 7009} |
| `chromeOtherPssKb` | {'int': 7009} |
| `chromeProcesses` | {'int': 7009} |
| `chromeProfiles` | {'int': 7009} |
| `chromeRendererMaxPssKb` | {'int': 7009} |
| `chromeRendererPssKb` | {'int': 7009} |
| `chromeRenderers` | {'int': 7009} |
| `chromeTabs` | {'int': 7009} |
| `chromeTabsProbedProfiles` | {'int': 7009} |
| `chromeUtilityPssKb` | {'int': 7009} |
| `desktopPssKb` | {'int': 7009} |
| `hostPssKb` | {'int': 7009} |
| `kind` | {'str': 7009} |
| `memAvailableKb` | {'int': 7009} |
| `memTotalKb` | {'int': 7009} |
| `otherPssKb` | {'int': 7009} |
| `processes` | {'int': 7009} |
| `pssFallbackProcesses` | {'int': 7009} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7009} |
| `boundedLogPssKb` | {'int': 7009} |
| `boxNodeOtherPssKb` | {'int': 7009} |
| `cookiePersistPssKb` | {'int': 7009} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7009} |
| `execDaemonWindowProcesses` | {'int': 7009} |
| `execDaemonWindowPssKb` | {'int': 7009} |
| `kind` | {'str': 7009} |
| `playwrightServerPssKb` | {'int': 7009} |
| `playwrightWorkerPssKb` | {'int': 7009} |
| `sandHostPssKb` | {'int': 7009} |
| `sessionSyncPssKb` | {'int': 7009} |
| `supervisorPssKb` | {'int': 7009} |
| `uaGovernorPssKb` | {'int': 7009} |
| `unrecognizedNodeProcesses` | {'int': 7009} |
| `unrecognizedNodePssKb` | {'int': 7009} |
| `webBotAuthPssKb` | {'int': 7009} |
| `windowRouterPssKb` | {'int': 7009} |
| `xfcePanelPssKb` | {'int': 7009} |
| `xvfbPssKb` | {'int': 7009} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1545} |
| `kind` | {'str': 1545} |
| `source` | {'str': 1545} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7009 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
