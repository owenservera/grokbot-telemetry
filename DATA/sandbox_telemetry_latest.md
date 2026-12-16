# sandbox_telemetry_parse — 2026-12-16 23:02:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4111676 lines=8952
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4009 |
| `process_role_sample` | 4009 |
| `store_fuse_start` | 924 |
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
| `chromeBrowserPssKb` | {'int': 4009} |
| `chromeGpuPssKb` | {'int': 4009} |
| `chromeOtherPssKb` | {'int': 4009} |
| `chromeProcesses` | {'int': 4009} |
| `chromeProfiles` | {'int': 4009} |
| `chromeRendererMaxPssKb` | {'int': 4009} |
| `chromeRendererPssKb` | {'int': 4009} |
| `chromeRenderers` | {'int': 4009} |
| `chromeTabs` | {'int': 4009} |
| `chromeTabsProbedProfiles` | {'int': 4009} |
| `chromeUtilityPssKb` | {'int': 4009} |
| `desktopPssKb` | {'int': 4009} |
| `hostPssKb` | {'int': 4009} |
| `kind` | {'str': 4009} |
| `memAvailableKb` | {'int': 4009} |
| `memTotalKb` | {'int': 4009} |
| `otherPssKb` | {'int': 4009} |
| `processes` | {'int': 4009} |
| `pssFallbackProcesses` | {'int': 4009} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4009} |
| `boundedLogPssKb` | {'int': 4009} |
| `boxNodeOtherPssKb` | {'int': 4009} |
| `cookiePersistPssKb` | {'int': 4009} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4009} |
| `execDaemonWindowProcesses` | {'int': 4009} |
| `execDaemonWindowPssKb` | {'int': 4009} |
| `kind` | {'str': 4009} |
| `playwrightServerPssKb` | {'int': 4009} |
| `playwrightWorkerPssKb` | {'int': 4009} |
| `sandHostPssKb` | {'int': 4009} |
| `sessionSyncPssKb` | {'int': 4009} |
| `supervisorPssKb` | {'int': 4009} |
| `uaGovernorPssKb` | {'int': 4009} |
| `unrecognizedNodeProcesses` | {'int': 4009} |
| `unrecognizedNodePssKb` | {'int': 4009} |
| `webBotAuthPssKb` | {'int': 4009} |
| `windowRouterPssKb` | {'int': 4009} |
| `xfcePanelPssKb` | {'int': 4009} |
| `xvfbPssKb` | {'int': 4009} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 924} |
| `kind` | {'str': 924} |
| `source` | {'str': 924} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4009 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
