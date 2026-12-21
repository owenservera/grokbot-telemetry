# sandbox_telemetry_parse — 2026-12-22 00:47:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7076165 lines=15342
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6905 |
| `process_role_sample` | 6905 |
| `store_fuse_start` | 1520 |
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
| `chromeBrowserPssKb` | {'int': 6905} |
| `chromeGpuPssKb` | {'int': 6905} |
| `chromeOtherPssKb` | {'int': 6905} |
| `chromeProcesses` | {'int': 6905} |
| `chromeProfiles` | {'int': 6905} |
| `chromeRendererMaxPssKb` | {'int': 6905} |
| `chromeRendererPssKb` | {'int': 6905} |
| `chromeRenderers` | {'int': 6905} |
| `chromeTabs` | {'int': 6905} |
| `chromeTabsProbedProfiles` | {'int': 6905} |
| `chromeUtilityPssKb` | {'int': 6905} |
| `desktopPssKb` | {'int': 6905} |
| `hostPssKb` | {'int': 6905} |
| `kind` | {'str': 6905} |
| `memAvailableKb` | {'int': 6905} |
| `memTotalKb` | {'int': 6905} |
| `otherPssKb` | {'int': 6905} |
| `processes` | {'int': 6905} |
| `pssFallbackProcesses` | {'int': 6905} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6905} |
| `boundedLogPssKb` | {'int': 6905} |
| `boxNodeOtherPssKb` | {'int': 6905} |
| `cookiePersistPssKb` | {'int': 6905} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6905} |
| `execDaemonWindowProcesses` | {'int': 6905} |
| `execDaemonWindowPssKb` | {'int': 6905} |
| `kind` | {'str': 6905} |
| `playwrightServerPssKb` | {'int': 6905} |
| `playwrightWorkerPssKb` | {'int': 6905} |
| `sandHostPssKb` | {'int': 6905} |
| `sessionSyncPssKb` | {'int': 6905} |
| `supervisorPssKb` | {'int': 6905} |
| `uaGovernorPssKb` | {'int': 6905} |
| `unrecognizedNodeProcesses` | {'int': 6905} |
| `unrecognizedNodePssKb` | {'int': 6905} |
| `webBotAuthPssKb` | {'int': 6905} |
| `windowRouterPssKb` | {'int': 6905} |
| `xfcePanelPssKb` | {'int': 6905} |
| `xvfbPssKb` | {'int': 6905} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1520} |
| `kind` | {'str': 1520} |
| `source` | {'str': 1520} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6905 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
