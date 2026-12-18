# sandbox_telemetry_parse — 2026-12-18 09:50:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5687749 lines=12335
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5547 |
| `process_role_sample` | 5547 |
| `store_fuse_start` | 1231 |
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
| `chromeBrowserPssKb` | {'int': 5547} |
| `chromeGpuPssKb` | {'int': 5547} |
| `chromeOtherPssKb` | {'int': 5547} |
| `chromeProcesses` | {'int': 5547} |
| `chromeProfiles` | {'int': 5547} |
| `chromeRendererMaxPssKb` | {'int': 5547} |
| `chromeRendererPssKb` | {'int': 5547} |
| `chromeRenderers` | {'int': 5547} |
| `chromeTabs` | {'int': 5547} |
| `chromeTabsProbedProfiles` | {'int': 5547} |
| `chromeUtilityPssKb` | {'int': 5547} |
| `desktopPssKb` | {'int': 5547} |
| `hostPssKb` | {'int': 5547} |
| `kind` | {'str': 5547} |
| `memAvailableKb` | {'int': 5547} |
| `memTotalKb` | {'int': 5547} |
| `otherPssKb` | {'int': 5547} |
| `processes` | {'int': 5547} |
| `pssFallbackProcesses` | {'int': 5547} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5547} |
| `boundedLogPssKb` | {'int': 5547} |
| `boxNodeOtherPssKb` | {'int': 5547} |
| `cookiePersistPssKb` | {'int': 5547} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5547} |
| `execDaemonWindowProcesses` | {'int': 5547} |
| `execDaemonWindowPssKb` | {'int': 5547} |
| `kind` | {'str': 5547} |
| `playwrightServerPssKb` | {'int': 5547} |
| `playwrightWorkerPssKb` | {'int': 5547} |
| `sandHostPssKb` | {'int': 5547} |
| `sessionSyncPssKb` | {'int': 5547} |
| `supervisorPssKb` | {'int': 5547} |
| `uaGovernorPssKb` | {'int': 5547} |
| `unrecognizedNodeProcesses` | {'int': 5547} |
| `unrecognizedNodePssKb` | {'int': 5547} |
| `webBotAuthPssKb` | {'int': 5547} |
| `windowRouterPssKb` | {'int': 5547} |
| `xfcePanelPssKb` | {'int': 5547} |
| `xvfbPssKb` | {'int': 5547} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1231} |
| `kind` | {'str': 1231} |
| `source` | {'str': 1231} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5547 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
