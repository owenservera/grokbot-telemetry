# sandbox_telemetry_parse — 2026-12-18 20:09:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6103732 lines=13246
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5953 |
| `process_role_sample` | 5953 |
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
| `chromeBrowserPssKb` | {'int': 5953} |
| `chromeGpuPssKb` | {'int': 5953} |
| `chromeOtherPssKb` | {'int': 5953} |
| `chromeProcesses` | {'int': 5953} |
| `chromeProfiles` | {'int': 5953} |
| `chromeRendererMaxPssKb` | {'int': 5953} |
| `chromeRendererPssKb` | {'int': 5953} |
| `chromeRenderers` | {'int': 5953} |
| `chromeTabs` | {'int': 5953} |
| `chromeTabsProbedProfiles` | {'int': 5953} |
| `chromeUtilityPssKb` | {'int': 5953} |
| `desktopPssKb` | {'int': 5953} |
| `hostPssKb` | {'int': 5953} |
| `kind` | {'str': 5953} |
| `memAvailableKb` | {'int': 5953} |
| `memTotalKb` | {'int': 5953} |
| `otherPssKb` | {'int': 5953} |
| `processes` | {'int': 5953} |
| `pssFallbackProcesses` | {'int': 5953} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5953} |
| `boundedLogPssKb` | {'int': 5953} |
| `boxNodeOtherPssKb` | {'int': 5953} |
| `cookiePersistPssKb` | {'int': 5953} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5953} |
| `execDaemonWindowProcesses` | {'int': 5953} |
| `execDaemonWindowPssKb` | {'int': 5953} |
| `kind` | {'str': 5953} |
| `playwrightServerPssKb` | {'int': 5953} |
| `playwrightWorkerPssKb` | {'int': 5953} |
| `sandHostPssKb` | {'int': 5953} |
| `sessionSyncPssKb` | {'int': 5953} |
| `supervisorPssKb` | {'int': 5953} |
| `uaGovernorPssKb` | {'int': 5953} |
| `unrecognizedNodeProcesses` | {'int': 5953} |
| `unrecognizedNodePssKb` | {'int': 5953} |
| `webBotAuthPssKb` | {'int': 5953} |
| `windowRouterPssKb` | {'int': 5953} |
| `xfcePanelPssKb` | {'int': 5953} |
| `xvfbPssKb` | {'int': 5953} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1330} |
| `kind` | {'str': 1330} |
| `source` | {'str': 1330} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5953 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
