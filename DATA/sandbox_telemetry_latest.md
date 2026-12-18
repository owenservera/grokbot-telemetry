# sandbox_telemetry_parse — 2026-12-18 09:52:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5688755 lines=12337
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5548 |
| `process_role_sample` | 5548 |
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
| `chromeBrowserPssKb` | {'int': 5548} |
| `chromeGpuPssKb` | {'int': 5548} |
| `chromeOtherPssKb` | {'int': 5548} |
| `chromeProcesses` | {'int': 5548} |
| `chromeProfiles` | {'int': 5548} |
| `chromeRendererMaxPssKb` | {'int': 5548} |
| `chromeRendererPssKb` | {'int': 5548} |
| `chromeRenderers` | {'int': 5548} |
| `chromeTabs` | {'int': 5548} |
| `chromeTabsProbedProfiles` | {'int': 5548} |
| `chromeUtilityPssKb` | {'int': 5548} |
| `desktopPssKb` | {'int': 5548} |
| `hostPssKb` | {'int': 5548} |
| `kind` | {'str': 5548} |
| `memAvailableKb` | {'int': 5548} |
| `memTotalKb` | {'int': 5548} |
| `otherPssKb` | {'int': 5548} |
| `processes` | {'int': 5548} |
| `pssFallbackProcesses` | {'int': 5548} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5548} |
| `boundedLogPssKb` | {'int': 5548} |
| `boxNodeOtherPssKb` | {'int': 5548} |
| `cookiePersistPssKb` | {'int': 5548} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5548} |
| `execDaemonWindowProcesses` | {'int': 5548} |
| `execDaemonWindowPssKb` | {'int': 5548} |
| `kind` | {'str': 5548} |
| `playwrightServerPssKb` | {'int': 5548} |
| `playwrightWorkerPssKb` | {'int': 5548} |
| `sandHostPssKb` | {'int': 5548} |
| `sessionSyncPssKb` | {'int': 5548} |
| `supervisorPssKb` | {'int': 5548} |
| `uaGovernorPssKb` | {'int': 5548} |
| `unrecognizedNodeProcesses` | {'int': 5548} |
| `unrecognizedNodePssKb` | {'int': 5548} |
| `webBotAuthPssKb` | {'int': 5548} |
| `windowRouterPssKb` | {'int': 5548} |
| `xfcePanelPssKb` | {'int': 5548} |
| `xvfbPssKb` | {'int': 5548} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1231} |
| `kind` | {'str': 1231} |
| `source` | {'str': 1231} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5548 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
