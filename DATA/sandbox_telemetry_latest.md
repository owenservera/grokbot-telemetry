# sandbox_telemetry_parse — 2026-12-23 05:24:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8247648 lines=17890
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8045 |
| `process_role_sample` | 8045 |
| `store_fuse_start` | 1788 |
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
| `chromeBrowserPssKb` | {'int': 8045} |
| `chromeGpuPssKb` | {'int': 8045} |
| `chromeOtherPssKb` | {'int': 8045} |
| `chromeProcesses` | {'int': 8045} |
| `chromeProfiles` | {'int': 8045} |
| `chromeRendererMaxPssKb` | {'int': 8045} |
| `chromeRendererPssKb` | {'int': 8045} |
| `chromeRenderers` | {'int': 8045} |
| `chromeTabs` | {'int': 8045} |
| `chromeTabsProbedProfiles` | {'int': 8045} |
| `chromeUtilityPssKb` | {'int': 8045} |
| `desktopPssKb` | {'int': 8045} |
| `hostPssKb` | {'int': 8045} |
| `kind` | {'str': 8045} |
| `memAvailableKb` | {'int': 8045} |
| `memTotalKb` | {'int': 8045} |
| `otherPssKb` | {'int': 8045} |
| `processes` | {'int': 8045} |
| `pssFallbackProcesses` | {'int': 8045} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8045} |
| `boundedLogPssKb` | {'int': 8045} |
| `boxNodeOtherPssKb` | {'int': 8045} |
| `cookiePersistPssKb` | {'int': 8045} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8045} |
| `execDaemonWindowProcesses` | {'int': 8045} |
| `execDaemonWindowPssKb` | {'int': 8045} |
| `kind` | {'str': 8045} |
| `playwrightServerPssKb` | {'int': 8045} |
| `playwrightWorkerPssKb` | {'int': 8045} |
| `sandHostPssKb` | {'int': 8045} |
| `sessionSyncPssKb` | {'int': 8045} |
| `supervisorPssKb` | {'int': 8045} |
| `uaGovernorPssKb` | {'int': 8045} |
| `unrecognizedNodeProcesses` | {'int': 8045} |
| `unrecognizedNodePssKb` | {'int': 8045} |
| `webBotAuthPssKb` | {'int': 8045} |
| `windowRouterPssKb` | {'int': 8045} |
| `xfcePanelPssKb` | {'int': 8045} |
| `xvfbPssKb` | {'int': 8045} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1788} |
| `kind` | {'str': 1788} |
| `source` | {'str': 1788} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8045 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
