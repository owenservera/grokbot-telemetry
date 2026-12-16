# sandbox_telemetry_parse — 2026-12-17 00:17:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4168184 lines=9074
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4064 |
| `process_role_sample` | 4064 |
| `store_fuse_start` | 936 |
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
| `chromeBrowserPssKb` | {'int': 4064} |
| `chromeGpuPssKb` | {'int': 4064} |
| `chromeOtherPssKb` | {'int': 4064} |
| `chromeProcesses` | {'int': 4064} |
| `chromeProfiles` | {'int': 4064} |
| `chromeRendererMaxPssKb` | {'int': 4064} |
| `chromeRendererPssKb` | {'int': 4064} |
| `chromeRenderers` | {'int': 4064} |
| `chromeTabs` | {'int': 4064} |
| `chromeTabsProbedProfiles` | {'int': 4064} |
| `chromeUtilityPssKb` | {'int': 4064} |
| `desktopPssKb` | {'int': 4064} |
| `hostPssKb` | {'int': 4064} |
| `kind` | {'str': 4064} |
| `memAvailableKb` | {'int': 4064} |
| `memTotalKb` | {'int': 4064} |
| `otherPssKb` | {'int': 4064} |
| `processes` | {'int': 4064} |
| `pssFallbackProcesses` | {'int': 4064} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4064} |
| `boundedLogPssKb` | {'int': 4064} |
| `boxNodeOtherPssKb` | {'int': 4064} |
| `cookiePersistPssKb` | {'int': 4064} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4064} |
| `execDaemonWindowProcesses` | {'int': 4064} |
| `execDaemonWindowPssKb` | {'int': 4064} |
| `kind` | {'str': 4064} |
| `playwrightServerPssKb` | {'int': 4064} |
| `playwrightWorkerPssKb` | {'int': 4064} |
| `sandHostPssKb` | {'int': 4064} |
| `sessionSyncPssKb` | {'int': 4064} |
| `supervisorPssKb` | {'int': 4064} |
| `uaGovernorPssKb` | {'int': 4064} |
| `unrecognizedNodeProcesses` | {'int': 4064} |
| `unrecognizedNodePssKb` | {'int': 4064} |
| `webBotAuthPssKb` | {'int': 4064} |
| `windowRouterPssKb` | {'int': 4064} |
| `xfcePanelPssKb` | {'int': 4064} |
| `xvfbPssKb` | {'int': 4064} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 936} |
| `kind` | {'str': 936} |
| `source` | {'str': 936} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4064 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
