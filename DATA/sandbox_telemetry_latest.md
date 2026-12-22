# sandbox_telemetry_parse — 2026-12-22 09:56:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7455669 lines=16172
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7275 |
| `process_role_sample` | 7275 |
| `store_fuse_start` | 1610 |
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
| `chromeBrowserPssKb` | {'int': 7275} |
| `chromeGpuPssKb` | {'int': 7275} |
| `chromeOtherPssKb` | {'int': 7275} |
| `chromeProcesses` | {'int': 7275} |
| `chromeProfiles` | {'int': 7275} |
| `chromeRendererMaxPssKb` | {'int': 7275} |
| `chromeRendererPssKb` | {'int': 7275} |
| `chromeRenderers` | {'int': 7275} |
| `chromeTabs` | {'int': 7275} |
| `chromeTabsProbedProfiles` | {'int': 7275} |
| `chromeUtilityPssKb` | {'int': 7275} |
| `desktopPssKb` | {'int': 7275} |
| `hostPssKb` | {'int': 7275} |
| `kind` | {'str': 7275} |
| `memAvailableKb` | {'int': 7275} |
| `memTotalKb` | {'int': 7275} |
| `otherPssKb` | {'int': 7275} |
| `processes` | {'int': 7275} |
| `pssFallbackProcesses` | {'int': 7275} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7275} |
| `boundedLogPssKb` | {'int': 7275} |
| `boxNodeOtherPssKb` | {'int': 7275} |
| `cookiePersistPssKb` | {'int': 7275} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7275} |
| `execDaemonWindowProcesses` | {'int': 7275} |
| `execDaemonWindowPssKb` | {'int': 7275} |
| `kind` | {'str': 7275} |
| `playwrightServerPssKb` | {'int': 7275} |
| `playwrightWorkerPssKb` | {'int': 7275} |
| `sandHostPssKb` | {'int': 7275} |
| `sessionSyncPssKb` | {'int': 7275} |
| `supervisorPssKb` | {'int': 7275} |
| `uaGovernorPssKb` | {'int': 7275} |
| `unrecognizedNodeProcesses` | {'int': 7275} |
| `unrecognizedNodePssKb` | {'int': 7275} |
| `webBotAuthPssKb` | {'int': 7275} |
| `windowRouterPssKb` | {'int': 7275} |
| `xfcePanelPssKb` | {'int': 7275} |
| `xvfbPssKb` | {'int': 7275} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1610} |
| `kind` | {'str': 1610} |
| `source` | {'str': 1610} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7275 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
