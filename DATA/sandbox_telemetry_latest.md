# sandbox_telemetry_parse — 2026-12-16 18:32:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3903466 lines=8507
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3806 |
| `process_role_sample` | 3806 |
| `store_fuse_start` | 885 |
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
| `chromeBrowserPssKb` | {'int': 3806} |
| `chromeGpuPssKb` | {'int': 3806} |
| `chromeOtherPssKb` | {'int': 3806} |
| `chromeProcesses` | {'int': 3806} |
| `chromeProfiles` | {'int': 3806} |
| `chromeRendererMaxPssKb` | {'int': 3806} |
| `chromeRendererPssKb` | {'int': 3806} |
| `chromeRenderers` | {'int': 3806} |
| `chromeTabs` | {'int': 3806} |
| `chromeTabsProbedProfiles` | {'int': 3806} |
| `chromeUtilityPssKb` | {'int': 3806} |
| `desktopPssKb` | {'int': 3806} |
| `hostPssKb` | {'int': 3806} |
| `kind` | {'str': 3806} |
| `memAvailableKb` | {'int': 3806} |
| `memTotalKb` | {'int': 3806} |
| `otherPssKb` | {'int': 3806} |
| `processes` | {'int': 3806} |
| `pssFallbackProcesses` | {'int': 3806} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3806} |
| `boundedLogPssKb` | {'int': 3806} |
| `boxNodeOtherPssKb` | {'int': 3806} |
| `cookiePersistPssKb` | {'int': 3806} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3806} |
| `execDaemonWindowProcesses` | {'int': 3806} |
| `execDaemonWindowPssKb` | {'int': 3806} |
| `kind` | {'str': 3806} |
| `playwrightServerPssKb` | {'int': 3806} |
| `playwrightWorkerPssKb` | {'int': 3806} |
| `sandHostPssKb` | {'int': 3806} |
| `sessionSyncPssKb` | {'int': 3806} |
| `supervisorPssKb` | {'int': 3806} |
| `uaGovernorPssKb` | {'int': 3806} |
| `unrecognizedNodeProcesses` | {'int': 3806} |
| `unrecognizedNodePssKb` | {'int': 3806} |
| `webBotAuthPssKb` | {'int': 3806} |
| `windowRouterPssKb` | {'int': 3806} |
| `xfcePanelPssKb` | {'int': 3806} |
| `xvfbPssKb` | {'int': 3806} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 885} |
| `kind` | {'str': 885} |
| `source` | {'str': 885} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3806 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
