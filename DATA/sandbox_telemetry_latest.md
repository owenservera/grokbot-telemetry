# sandbox_telemetry_parse — 2026-12-14 22:28:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1980369 lines=4365
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1933 |
| `process_role_sample` | 1933 |
| `store_fuse_start` | 491 |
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
| `chromeBrowserPssKb` | {'int': 1933} |
| `chromeGpuPssKb` | {'int': 1933} |
| `chromeOtherPssKb` | {'int': 1933} |
| `chromeProcesses` | {'int': 1933} |
| `chromeProfiles` | {'int': 1933} |
| `chromeRendererMaxPssKb` | {'int': 1933} |
| `chromeRendererPssKb` | {'int': 1933} |
| `chromeRenderers` | {'int': 1933} |
| `chromeTabs` | {'int': 1933} |
| `chromeTabsProbedProfiles` | {'int': 1933} |
| `chromeUtilityPssKb` | {'int': 1933} |
| `desktopPssKb` | {'int': 1933} |
| `hostPssKb` | {'int': 1933} |
| `kind` | {'str': 1933} |
| `memAvailableKb` | {'int': 1933} |
| `memTotalKb` | {'int': 1933} |
| `otherPssKb` | {'int': 1933} |
| `processes` | {'int': 1933} |
| `pssFallbackProcesses` | {'int': 1933} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1933} |
| `boundedLogPssKb` | {'int': 1933} |
| `boxNodeOtherPssKb` | {'int': 1933} |
| `cookiePersistPssKb` | {'int': 1933} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1933} |
| `execDaemonWindowProcesses` | {'int': 1933} |
| `execDaemonWindowPssKb` | {'int': 1933} |
| `kind` | {'str': 1933} |
| `playwrightServerPssKb` | {'int': 1933} |
| `playwrightWorkerPssKb` | {'int': 1933} |
| `sandHostPssKb` | {'int': 1933} |
| `sessionSyncPssKb` | {'int': 1933} |
| `supervisorPssKb` | {'int': 1933} |
| `uaGovernorPssKb` | {'int': 1933} |
| `unrecognizedNodeProcesses` | {'int': 1933} |
| `unrecognizedNodePssKb` | {'int': 1933} |
| `webBotAuthPssKb` | {'int': 1933} |
| `windowRouterPssKb` | {'int': 1933} |
| `xfcePanelPssKb` | {'int': 1933} |
| `xvfbPssKb` | {'int': 1933} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 491} |
| `kind` | {'str': 491} |
| `source` | {'str': 491} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1933 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
