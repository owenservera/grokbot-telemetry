# sandbox_telemetry_parse — 2026-12-18 20:08:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6102726 lines=13244
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5952 |
| `process_role_sample` | 5952 |
| `store_fuse_start` | 1330 |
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
| `chromeBrowserPssKb` | {'int': 5952} |
| `chromeGpuPssKb` | {'int': 5952} |
| `chromeOtherPssKb` | {'int': 5952} |
| `chromeProcesses` | {'int': 5952} |
| `chromeProfiles` | {'int': 5952} |
| `chromeRendererMaxPssKb` | {'int': 5952} |
| `chromeRendererPssKb` | {'int': 5952} |
| `chromeRenderers` | {'int': 5952} |
| `chromeTabs` | {'int': 5952} |
| `chromeTabsProbedProfiles` | {'int': 5952} |
| `chromeUtilityPssKb` | {'int': 5952} |
| `desktopPssKb` | {'int': 5952} |
| `hostPssKb` | {'int': 5952} |
| `kind` | {'str': 5952} |
| `memAvailableKb` | {'int': 5952} |
| `memTotalKb` | {'int': 5952} |
| `otherPssKb` | {'int': 5952} |
| `processes` | {'int': 5952} |
| `pssFallbackProcesses` | {'int': 5952} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5952} |
| `boundedLogPssKb` | {'int': 5952} |
| `boxNodeOtherPssKb` | {'int': 5952} |
| `cookiePersistPssKb` | {'int': 5952} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5952} |
| `execDaemonWindowProcesses` | {'int': 5952} |
| `execDaemonWindowPssKb` | {'int': 5952} |
| `kind` | {'str': 5952} |
| `playwrightServerPssKb` | {'int': 5952} |
| `playwrightWorkerPssKb` | {'int': 5952} |
| `sandHostPssKb` | {'int': 5952} |
| `sessionSyncPssKb` | {'int': 5952} |
| `supervisorPssKb` | {'int': 5952} |
| `uaGovernorPssKb` | {'int': 5952} |
| `unrecognizedNodeProcesses` | {'int': 5952} |
| `unrecognizedNodePssKb` | {'int': 5952} |
| `webBotAuthPssKb` | {'int': 5952} |
| `windowRouterPssKb` | {'int': 5952} |
| `xfcePanelPssKb` | {'int': 5952} |
| `xvfbPssKb` | {'int': 5952} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1330} |
| `kind` | {'str': 1330} |
| `source` | {'str': 1330} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5952 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
