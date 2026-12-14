# sandbox_telemetry_parse — 2026-12-14 14:16:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1633010 lines=3612
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1595 |
| `process_role_sample` | 1595 |
| `store_fuse_start` | 414 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1595} |
| `chromeGpuPssKb` | {'int': 1595} |
| `chromeOtherPssKb` | {'int': 1595} |
| `chromeProcesses` | {'int': 1595} |
| `chromeProfiles` | {'int': 1595} |
| `chromeRendererMaxPssKb` | {'int': 1595} |
| `chromeRendererPssKb` | {'int': 1595} |
| `chromeRenderers` | {'int': 1595} |
| `chromeTabs` | {'int': 1595} |
| `chromeTabsProbedProfiles` | {'int': 1595} |
| `chromeUtilityPssKb` | {'int': 1595} |
| `desktopPssKb` | {'int': 1595} |
| `hostPssKb` | {'int': 1595} |
| `kind` | {'str': 1595} |
| `memAvailableKb` | {'int': 1595} |
| `memTotalKb` | {'int': 1595} |
| `otherPssKb` | {'int': 1595} |
| `processes` | {'int': 1595} |
| `pssFallbackProcesses` | {'int': 1595} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1595} |
| `boundedLogPssKb` | {'int': 1595} |
| `boxNodeOtherPssKb` | {'int': 1595} |
| `cookiePersistPssKb` | {'int': 1595} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1595} |
| `execDaemonWindowProcesses` | {'int': 1595} |
| `execDaemonWindowPssKb` | {'int': 1595} |
| `kind` | {'str': 1595} |
| `playwrightServerPssKb` | {'int': 1595} |
| `playwrightWorkerPssKb` | {'int': 1595} |
| `sandHostPssKb` | {'int': 1595} |
| `sessionSyncPssKb` | {'int': 1595} |
| `supervisorPssKb` | {'int': 1595} |
| `uaGovernorPssKb` | {'int': 1595} |
| `unrecognizedNodeProcesses` | {'int': 1595} |
| `unrecognizedNodePssKb` | {'int': 1595} |
| `webBotAuthPssKb` | {'int': 1595} |
| `windowRouterPssKb` | {'int': 1595} |
| `xfcePanelPssKb` | {'int': 1595} |
| `xvfbPssKb` | {'int': 1595} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 414} |
| `kind` | {'str': 414} |
| `source` | {'str': 414} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1595 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
