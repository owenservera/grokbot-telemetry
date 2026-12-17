# sandbox_telemetry_parse — 2026-12-17 02:23:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4270517 lines=9290
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4164 |
| `process_role_sample` | 4164 |
| `store_fuse_start` | 952 |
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
| `chromeBrowserPssKb` | {'int': 4164} |
| `chromeGpuPssKb` | {'int': 4164} |
| `chromeOtherPssKb` | {'int': 4164} |
| `chromeProcesses` | {'int': 4164} |
| `chromeProfiles` | {'int': 4164} |
| `chromeRendererMaxPssKb` | {'int': 4164} |
| `chromeRendererPssKb` | {'int': 4164} |
| `chromeRenderers` | {'int': 4164} |
| `chromeTabs` | {'int': 4164} |
| `chromeTabsProbedProfiles` | {'int': 4164} |
| `chromeUtilityPssKb` | {'int': 4164} |
| `desktopPssKb` | {'int': 4164} |
| `hostPssKb` | {'int': 4164} |
| `kind` | {'str': 4164} |
| `memAvailableKb` | {'int': 4164} |
| `memTotalKb` | {'int': 4164} |
| `otherPssKb` | {'int': 4164} |
| `processes` | {'int': 4164} |
| `pssFallbackProcesses` | {'int': 4164} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4164} |
| `boundedLogPssKb` | {'int': 4164} |
| `boxNodeOtherPssKb` | {'int': 4164} |
| `cookiePersistPssKb` | {'int': 4164} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4164} |
| `execDaemonWindowProcesses` | {'int': 4164} |
| `execDaemonWindowPssKb` | {'int': 4164} |
| `kind` | {'str': 4164} |
| `playwrightServerPssKb` | {'int': 4164} |
| `playwrightWorkerPssKb` | {'int': 4164} |
| `sandHostPssKb` | {'int': 4164} |
| `sessionSyncPssKb` | {'int': 4164} |
| `supervisorPssKb` | {'int': 4164} |
| `uaGovernorPssKb` | {'int': 4164} |
| `unrecognizedNodeProcesses` | {'int': 4164} |
| `unrecognizedNodePssKb` | {'int': 4164} |
| `webBotAuthPssKb` | {'int': 4164} |
| `windowRouterPssKb` | {'int': 4164} |
| `xfcePanelPssKb` | {'int': 4164} |
| `xvfbPssKb` | {'int': 4164} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 952} |
| `kind` | {'str': 952} |
| `source` | {'str': 952} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4164 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
