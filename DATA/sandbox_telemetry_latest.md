# sandbox_telemetry_parse — 2026-12-16 21:35:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4042943 lines=8805
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3942 |
| `process_role_sample` | 3942 |
| `store_fuse_start` | 911 |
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
| `chromeBrowserPssKb` | {'int': 3942} |
| `chromeGpuPssKb` | {'int': 3942} |
| `chromeOtherPssKb` | {'int': 3942} |
| `chromeProcesses` | {'int': 3942} |
| `chromeProfiles` | {'int': 3942} |
| `chromeRendererMaxPssKb` | {'int': 3942} |
| `chromeRendererPssKb` | {'int': 3942} |
| `chromeRenderers` | {'int': 3942} |
| `chromeTabs` | {'int': 3942} |
| `chromeTabsProbedProfiles` | {'int': 3942} |
| `chromeUtilityPssKb` | {'int': 3942} |
| `desktopPssKb` | {'int': 3942} |
| `hostPssKb` | {'int': 3942} |
| `kind` | {'str': 3942} |
| `memAvailableKb` | {'int': 3942} |
| `memTotalKb` | {'int': 3942} |
| `otherPssKb` | {'int': 3942} |
| `processes` | {'int': 3942} |
| `pssFallbackProcesses` | {'int': 3942} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3942} |
| `boundedLogPssKb` | {'int': 3942} |
| `boxNodeOtherPssKb` | {'int': 3942} |
| `cookiePersistPssKb` | {'int': 3942} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3942} |
| `execDaemonWindowProcesses` | {'int': 3942} |
| `execDaemonWindowPssKb` | {'int': 3942} |
| `kind` | {'str': 3942} |
| `playwrightServerPssKb` | {'int': 3942} |
| `playwrightWorkerPssKb` | {'int': 3942} |
| `sandHostPssKb` | {'int': 3942} |
| `sessionSyncPssKb` | {'int': 3942} |
| `supervisorPssKb` | {'int': 3942} |
| `uaGovernorPssKb` | {'int': 3942} |
| `unrecognizedNodeProcesses` | {'int': 3942} |
| `unrecognizedNodePssKb` | {'int': 3942} |
| `webBotAuthPssKb` | {'int': 3942} |
| `windowRouterPssKb` | {'int': 3942} |
| `xfcePanelPssKb` | {'int': 3942} |
| `xvfbPssKb` | {'int': 3942} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 911} |
| `kind` | {'str': 911} |
| `source` | {'str': 911} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3942 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
