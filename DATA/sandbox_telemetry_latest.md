# sandbox_telemetry_parse — 2026-12-15 07:09:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2357847 lines=5177
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2301 |
| `process_role_sample` | 2301 |
| `store_fuse_start` | 567 |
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
| `chromeBrowserPssKb` | {'int': 2301} |
| `chromeGpuPssKb` | {'int': 2301} |
| `chromeOtherPssKb` | {'int': 2301} |
| `chromeProcesses` | {'int': 2301} |
| `chromeProfiles` | {'int': 2301} |
| `chromeRendererMaxPssKb` | {'int': 2301} |
| `chromeRendererPssKb` | {'int': 2301} |
| `chromeRenderers` | {'int': 2301} |
| `chromeTabs` | {'int': 2301} |
| `chromeTabsProbedProfiles` | {'int': 2301} |
| `chromeUtilityPssKb` | {'int': 2301} |
| `desktopPssKb` | {'int': 2301} |
| `hostPssKb` | {'int': 2301} |
| `kind` | {'str': 2301} |
| `memAvailableKb` | {'int': 2301} |
| `memTotalKb` | {'int': 2301} |
| `otherPssKb` | {'int': 2301} |
| `processes` | {'int': 2301} |
| `pssFallbackProcesses` | {'int': 2301} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2301} |
| `boundedLogPssKb` | {'int': 2301} |
| `boxNodeOtherPssKb` | {'int': 2301} |
| `cookiePersistPssKb` | {'int': 2301} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2301} |
| `execDaemonWindowProcesses` | {'int': 2301} |
| `execDaemonWindowPssKb` | {'int': 2301} |
| `kind` | {'str': 2301} |
| `playwrightServerPssKb` | {'int': 2301} |
| `playwrightWorkerPssKb` | {'int': 2301} |
| `sandHostPssKb` | {'int': 2301} |
| `sessionSyncPssKb` | {'int': 2301} |
| `supervisorPssKb` | {'int': 2301} |
| `uaGovernorPssKb` | {'int': 2301} |
| `unrecognizedNodeProcesses` | {'int': 2301} |
| `unrecognizedNodePssKb` | {'int': 2301} |
| `webBotAuthPssKb` | {'int': 2301} |
| `windowRouterPssKb` | {'int': 2301} |
| `xfcePanelPssKb` | {'int': 2301} |
| `xvfbPssKb` | {'int': 2301} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 567} |
| `kind` | {'str': 567} |
| `source` | {'str': 567} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2301 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
