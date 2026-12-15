# sandbox_telemetry_parse — 2026-12-15 07:17:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2365929 lines=5193
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2309 |
| `process_role_sample` | 2309 |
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
| `chromeBrowserPssKb` | {'int': 2309} |
| `chromeGpuPssKb` | {'int': 2309} |
| `chromeOtherPssKb` | {'int': 2309} |
| `chromeProcesses` | {'int': 2309} |
| `chromeProfiles` | {'int': 2309} |
| `chromeRendererMaxPssKb` | {'int': 2309} |
| `chromeRendererPssKb` | {'int': 2309} |
| `chromeRenderers` | {'int': 2309} |
| `chromeTabs` | {'int': 2309} |
| `chromeTabsProbedProfiles` | {'int': 2309} |
| `chromeUtilityPssKb` | {'int': 2309} |
| `desktopPssKb` | {'int': 2309} |
| `hostPssKb` | {'int': 2309} |
| `kind` | {'str': 2309} |
| `memAvailableKb` | {'int': 2309} |
| `memTotalKb` | {'int': 2309} |
| `otherPssKb` | {'int': 2309} |
| `processes` | {'int': 2309} |
| `pssFallbackProcesses` | {'int': 2309} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2309} |
| `boundedLogPssKb` | {'int': 2309} |
| `boxNodeOtherPssKb` | {'int': 2309} |
| `cookiePersistPssKb` | {'int': 2309} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2309} |
| `execDaemonWindowProcesses` | {'int': 2309} |
| `execDaemonWindowPssKb` | {'int': 2309} |
| `kind` | {'str': 2309} |
| `playwrightServerPssKb` | {'int': 2309} |
| `playwrightWorkerPssKb` | {'int': 2309} |
| `sandHostPssKb` | {'int': 2309} |
| `sessionSyncPssKb` | {'int': 2309} |
| `supervisorPssKb` | {'int': 2309} |
| `uaGovernorPssKb` | {'int': 2309} |
| `unrecognizedNodeProcesses` | {'int': 2309} |
| `unrecognizedNodePssKb` | {'int': 2309} |
| `webBotAuthPssKb` | {'int': 2309} |
| `windowRouterPssKb` | {'int': 2309} |
| `xfcePanelPssKb` | {'int': 2309} |
| `xvfbPssKb` | {'int': 2309} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 567} |
| `kind` | {'str': 567} |
| `source` | {'str': 567} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2309 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
