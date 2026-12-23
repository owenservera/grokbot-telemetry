# sandbox_telemetry_parse — 2026-12-23 08:06:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8385228 lines=18174
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8180 |
| `process_role_sample` | 8180 |
| `store_fuse_start` | 1802 |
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
| `chromeBrowserPssKb` | {'int': 8180} |
| `chromeGpuPssKb` | {'int': 8180} |
| `chromeOtherPssKb` | {'int': 8180} |
| `chromeProcesses` | {'int': 8180} |
| `chromeProfiles` | {'int': 8180} |
| `chromeRendererMaxPssKb` | {'int': 8180} |
| `chromeRendererPssKb` | {'int': 8180} |
| `chromeRenderers` | {'int': 8180} |
| `chromeTabs` | {'int': 8180} |
| `chromeTabsProbedProfiles` | {'int': 8180} |
| `chromeUtilityPssKb` | {'int': 8180} |
| `desktopPssKb` | {'int': 8180} |
| `hostPssKb` | {'int': 8180} |
| `kind` | {'str': 8180} |
| `memAvailableKb` | {'int': 8180} |
| `memTotalKb` | {'int': 8180} |
| `otherPssKb` | {'int': 8180} |
| `processes` | {'int': 8180} |
| `pssFallbackProcesses` | {'int': 8180} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8180} |
| `boundedLogPssKb` | {'int': 8180} |
| `boxNodeOtherPssKb` | {'int': 8180} |
| `cookiePersistPssKb` | {'int': 8180} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8180} |
| `execDaemonWindowProcesses` | {'int': 8180} |
| `execDaemonWindowPssKb` | {'int': 8180} |
| `kind` | {'str': 8180} |
| `playwrightServerPssKb` | {'int': 8180} |
| `playwrightWorkerPssKb` | {'int': 8180} |
| `sandHostPssKb` | {'int': 8180} |
| `sessionSyncPssKb` | {'int': 8180} |
| `supervisorPssKb` | {'int': 8180} |
| `uaGovernorPssKb` | {'int': 8180} |
| `unrecognizedNodeProcesses` | {'int': 8180} |
| `unrecognizedNodePssKb` | {'int': 8180} |
| `webBotAuthPssKb` | {'int': 8180} |
| `windowRouterPssKb` | {'int': 8180} |
| `xfcePanelPssKb` | {'int': 8180} |
| `xvfbPssKb` | {'int': 8180} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1802} |
| `kind` | {'str': 1802} |
| `source` | {'str': 1802} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8180 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
