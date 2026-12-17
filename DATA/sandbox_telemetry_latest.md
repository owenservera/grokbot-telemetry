# sandbox_telemetry_parse — 2026-12-17 18:43:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5025655 lines=10908
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4900 |
| `process_role_sample` | 4900 |
| `store_fuse_start` | 1098 |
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
| `chromeBrowserPssKb` | {'int': 4900} |
| `chromeGpuPssKb` | {'int': 4900} |
| `chromeOtherPssKb` | {'int': 4900} |
| `chromeProcesses` | {'int': 4900} |
| `chromeProfiles` | {'int': 4900} |
| `chromeRendererMaxPssKb` | {'int': 4900} |
| `chromeRendererPssKb` | {'int': 4900} |
| `chromeRenderers` | {'int': 4900} |
| `chromeTabs` | {'int': 4900} |
| `chromeTabsProbedProfiles` | {'int': 4900} |
| `chromeUtilityPssKb` | {'int': 4900} |
| `desktopPssKb` | {'int': 4900} |
| `hostPssKb` | {'int': 4900} |
| `kind` | {'str': 4900} |
| `memAvailableKb` | {'int': 4900} |
| `memTotalKb` | {'int': 4900} |
| `otherPssKb` | {'int': 4900} |
| `processes` | {'int': 4900} |
| `pssFallbackProcesses` | {'int': 4900} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4900} |
| `boundedLogPssKb` | {'int': 4900} |
| `boxNodeOtherPssKb` | {'int': 4900} |
| `cookiePersistPssKb` | {'int': 4900} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4900} |
| `execDaemonWindowProcesses` | {'int': 4900} |
| `execDaemonWindowPssKb` | {'int': 4900} |
| `kind` | {'str': 4900} |
| `playwrightServerPssKb` | {'int': 4900} |
| `playwrightWorkerPssKb` | {'int': 4900} |
| `sandHostPssKb` | {'int': 4900} |
| `sessionSyncPssKb` | {'int': 4900} |
| `supervisorPssKb` | {'int': 4900} |
| `uaGovernorPssKb` | {'int': 4900} |
| `unrecognizedNodeProcesses` | {'int': 4900} |
| `unrecognizedNodePssKb` | {'int': 4900} |
| `webBotAuthPssKb` | {'int': 4900} |
| `windowRouterPssKb` | {'int': 4900} |
| `xfcePanelPssKb` | {'int': 4900} |
| `xvfbPssKb` | {'int': 4900} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1098} |
| `kind` | {'str': 1098} |
| `source` | {'str': 1098} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4900 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
