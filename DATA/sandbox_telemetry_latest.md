# sandbox_telemetry_parse — 2026-12-23 05:20:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8244541 lines=17883
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8042 |
| `process_role_sample` | 8042 |
| `store_fuse_start` | 1787 |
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
| `chromeBrowserPssKb` | {'int': 8042} |
| `chromeGpuPssKb` | {'int': 8042} |
| `chromeOtherPssKb` | {'int': 8042} |
| `chromeProcesses` | {'int': 8042} |
| `chromeProfiles` | {'int': 8042} |
| `chromeRendererMaxPssKb` | {'int': 8042} |
| `chromeRendererPssKb` | {'int': 8042} |
| `chromeRenderers` | {'int': 8042} |
| `chromeTabs` | {'int': 8042} |
| `chromeTabsProbedProfiles` | {'int': 8042} |
| `chromeUtilityPssKb` | {'int': 8042} |
| `desktopPssKb` | {'int': 8042} |
| `hostPssKb` | {'int': 8042} |
| `kind` | {'str': 8042} |
| `memAvailableKb` | {'int': 8042} |
| `memTotalKb` | {'int': 8042} |
| `otherPssKb` | {'int': 8042} |
| `processes` | {'int': 8042} |
| `pssFallbackProcesses` | {'int': 8042} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8042} |
| `boundedLogPssKb` | {'int': 8042} |
| `boxNodeOtherPssKb` | {'int': 8042} |
| `cookiePersistPssKb` | {'int': 8042} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8042} |
| `execDaemonWindowProcesses` | {'int': 8042} |
| `execDaemonWindowPssKb` | {'int': 8042} |
| `kind` | {'str': 8042} |
| `playwrightServerPssKb` | {'int': 8042} |
| `playwrightWorkerPssKb` | {'int': 8042} |
| `sandHostPssKb` | {'int': 8042} |
| `sessionSyncPssKb` | {'int': 8042} |
| `supervisorPssKb` | {'int': 8042} |
| `uaGovernorPssKb` | {'int': 8042} |
| `unrecognizedNodeProcesses` | {'int': 8042} |
| `unrecognizedNodePssKb` | {'int': 8042} |
| `webBotAuthPssKb` | {'int': 8042} |
| `windowRouterPssKb` | {'int': 8042} |
| `xfcePanelPssKb` | {'int': 8042} |
| `xvfbPssKb` | {'int': 8042} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1787} |
| `kind` | {'str': 1787} |
| `source` | {'str': 1787} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8042 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
