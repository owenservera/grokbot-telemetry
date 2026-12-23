# sandbox_telemetry_parse — 2026-12-23 04:34:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8210869 lines=17813
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8009 |
| `process_role_sample` | 8009 |
| `store_fuse_start` | 1783 |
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
| `chromeBrowserPssKb` | {'int': 8009} |
| `chromeGpuPssKb` | {'int': 8009} |
| `chromeOtherPssKb` | {'int': 8009} |
| `chromeProcesses` | {'int': 8009} |
| `chromeProfiles` | {'int': 8009} |
| `chromeRendererMaxPssKb` | {'int': 8009} |
| `chromeRendererPssKb` | {'int': 8009} |
| `chromeRenderers` | {'int': 8009} |
| `chromeTabs` | {'int': 8009} |
| `chromeTabsProbedProfiles` | {'int': 8009} |
| `chromeUtilityPssKb` | {'int': 8009} |
| `desktopPssKb` | {'int': 8009} |
| `hostPssKb` | {'int': 8009} |
| `kind` | {'str': 8009} |
| `memAvailableKb` | {'int': 8009} |
| `memTotalKb` | {'int': 8009} |
| `otherPssKb` | {'int': 8009} |
| `processes` | {'int': 8009} |
| `pssFallbackProcesses` | {'int': 8009} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8009} |
| `boundedLogPssKb` | {'int': 8009} |
| `boxNodeOtherPssKb` | {'int': 8009} |
| `cookiePersistPssKb` | {'int': 8009} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8009} |
| `execDaemonWindowProcesses` | {'int': 8009} |
| `execDaemonWindowPssKb` | {'int': 8009} |
| `kind` | {'str': 8009} |
| `playwrightServerPssKb` | {'int': 8009} |
| `playwrightWorkerPssKb` | {'int': 8009} |
| `sandHostPssKb` | {'int': 8009} |
| `sessionSyncPssKb` | {'int': 8009} |
| `supervisorPssKb` | {'int': 8009} |
| `uaGovernorPssKb` | {'int': 8009} |
| `unrecognizedNodeProcesses` | {'int': 8009} |
| `unrecognizedNodePssKb` | {'int': 8009} |
| `webBotAuthPssKb` | {'int': 8009} |
| `windowRouterPssKb` | {'int': 8009} |
| `xfcePanelPssKb` | {'int': 8009} |
| `xvfbPssKb` | {'int': 8009} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1783} |
| `kind` | {'str': 1783} |
| `source` | {'str': 1783} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8009 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
