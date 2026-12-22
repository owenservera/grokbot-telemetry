# sandbox_telemetry_parse — 2026-12-22 08:23:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7397921 lines=16045
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7219 |
| `process_role_sample` | 7219 |
| `store_fuse_start` | 1595 |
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
| `chromeBrowserPssKb` | {'int': 7219} |
| `chromeGpuPssKb` | {'int': 7219} |
| `chromeOtherPssKb` | {'int': 7219} |
| `chromeProcesses` | {'int': 7219} |
| `chromeProfiles` | {'int': 7219} |
| `chromeRendererMaxPssKb` | {'int': 7219} |
| `chromeRendererPssKb` | {'int': 7219} |
| `chromeRenderers` | {'int': 7219} |
| `chromeTabs` | {'int': 7219} |
| `chromeTabsProbedProfiles` | {'int': 7219} |
| `chromeUtilityPssKb` | {'int': 7219} |
| `desktopPssKb` | {'int': 7219} |
| `hostPssKb` | {'int': 7219} |
| `kind` | {'str': 7219} |
| `memAvailableKb` | {'int': 7219} |
| `memTotalKb` | {'int': 7219} |
| `otherPssKb` | {'int': 7219} |
| `processes` | {'int': 7219} |
| `pssFallbackProcesses` | {'int': 7219} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7219} |
| `boundedLogPssKb` | {'int': 7219} |
| `boxNodeOtherPssKb` | {'int': 7219} |
| `cookiePersistPssKb` | {'int': 7219} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7219} |
| `execDaemonWindowProcesses` | {'int': 7219} |
| `execDaemonWindowPssKb` | {'int': 7219} |
| `kind` | {'str': 7219} |
| `playwrightServerPssKb` | {'int': 7219} |
| `playwrightWorkerPssKb` | {'int': 7219} |
| `sandHostPssKb` | {'int': 7219} |
| `sessionSyncPssKb` | {'int': 7219} |
| `supervisorPssKb` | {'int': 7219} |
| `uaGovernorPssKb` | {'int': 7219} |
| `unrecognizedNodeProcesses` | {'int': 7219} |
| `unrecognizedNodePssKb` | {'int': 7219} |
| `webBotAuthPssKb` | {'int': 7219} |
| `windowRouterPssKb` | {'int': 7219} |
| `xfcePanelPssKb` | {'int': 7219} |
| `xvfbPssKb` | {'int': 7219} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1595} |
| `kind` | {'str': 1595} |
| `source` | {'str': 1595} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7219 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
