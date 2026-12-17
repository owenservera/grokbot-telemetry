# sandbox_telemetry_parse — 2026-12-17 01:34:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4235619 lines=9215
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4130 |
| `process_role_sample` | 4130 |
| `store_fuse_start` | 945 |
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
| `chromeBrowserPssKb` | {'int': 4130} |
| `chromeGpuPssKb` | {'int': 4130} |
| `chromeOtherPssKb` | {'int': 4130} |
| `chromeProcesses` | {'int': 4130} |
| `chromeProfiles` | {'int': 4130} |
| `chromeRendererMaxPssKb` | {'int': 4130} |
| `chromeRendererPssKb` | {'int': 4130} |
| `chromeRenderers` | {'int': 4130} |
| `chromeTabs` | {'int': 4130} |
| `chromeTabsProbedProfiles` | {'int': 4130} |
| `chromeUtilityPssKb` | {'int': 4130} |
| `desktopPssKb` | {'int': 4130} |
| `hostPssKb` | {'int': 4130} |
| `kind` | {'str': 4130} |
| `memAvailableKb` | {'int': 4130} |
| `memTotalKb` | {'int': 4130} |
| `otherPssKb` | {'int': 4130} |
| `processes` | {'int': 4130} |
| `pssFallbackProcesses` | {'int': 4130} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4130} |
| `boundedLogPssKb` | {'int': 4130} |
| `boxNodeOtherPssKb` | {'int': 4130} |
| `cookiePersistPssKb` | {'int': 4130} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4130} |
| `execDaemonWindowProcesses` | {'int': 4130} |
| `execDaemonWindowPssKb` | {'int': 4130} |
| `kind` | {'str': 4130} |
| `playwrightServerPssKb` | {'int': 4130} |
| `playwrightWorkerPssKb` | {'int': 4130} |
| `sandHostPssKb` | {'int': 4130} |
| `sessionSyncPssKb` | {'int': 4130} |
| `supervisorPssKb` | {'int': 4130} |
| `uaGovernorPssKb` | {'int': 4130} |
| `unrecognizedNodeProcesses` | {'int': 4130} |
| `unrecognizedNodePssKb` | {'int': 4130} |
| `webBotAuthPssKb` | {'int': 4130} |
| `windowRouterPssKb` | {'int': 4130} |
| `xfcePanelPssKb` | {'int': 4130} |
| `xvfbPssKb` | {'int': 4130} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 945} |
| `kind` | {'str': 945} |
| `source` | {'str': 945} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4130 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
