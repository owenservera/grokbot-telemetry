# sandbox_telemetry_parse — 2026-12-16 20:08:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3972340 lines=8656
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3873 |
| `process_role_sample` | 3873 |
| `store_fuse_start` | 900 |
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
| `chromeBrowserPssKb` | {'int': 3873} |
| `chromeGpuPssKb` | {'int': 3873} |
| `chromeOtherPssKb` | {'int': 3873} |
| `chromeProcesses` | {'int': 3873} |
| `chromeProfiles` | {'int': 3873} |
| `chromeRendererMaxPssKb` | {'int': 3873} |
| `chromeRendererPssKb` | {'int': 3873} |
| `chromeRenderers` | {'int': 3873} |
| `chromeTabs` | {'int': 3873} |
| `chromeTabsProbedProfiles` | {'int': 3873} |
| `chromeUtilityPssKb` | {'int': 3873} |
| `desktopPssKb` | {'int': 3873} |
| `hostPssKb` | {'int': 3873} |
| `kind` | {'str': 3873} |
| `memAvailableKb` | {'int': 3873} |
| `memTotalKb` | {'int': 3873} |
| `otherPssKb` | {'int': 3873} |
| `processes` | {'int': 3873} |
| `pssFallbackProcesses` | {'int': 3873} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3873} |
| `boundedLogPssKb` | {'int': 3873} |
| `boxNodeOtherPssKb` | {'int': 3873} |
| `cookiePersistPssKb` | {'int': 3873} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3873} |
| `execDaemonWindowProcesses` | {'int': 3873} |
| `execDaemonWindowPssKb` | {'int': 3873} |
| `kind` | {'str': 3873} |
| `playwrightServerPssKb` | {'int': 3873} |
| `playwrightWorkerPssKb` | {'int': 3873} |
| `sandHostPssKb` | {'int': 3873} |
| `sessionSyncPssKb` | {'int': 3873} |
| `supervisorPssKb` | {'int': 3873} |
| `uaGovernorPssKb` | {'int': 3873} |
| `unrecognizedNodeProcesses` | {'int': 3873} |
| `unrecognizedNodePssKb` | {'int': 3873} |
| `webBotAuthPssKb` | {'int': 3873} |
| `windowRouterPssKb` | {'int': 3873} |
| `xfcePanelPssKb` | {'int': 3873} |
| `xvfbPssKb` | {'int': 3873} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 900} |
| `kind` | {'str': 900} |
| `source` | {'str': 900} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3873 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
