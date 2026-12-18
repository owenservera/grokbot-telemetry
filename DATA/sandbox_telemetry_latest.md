# sandbox_telemetry_parse — 2026-12-18 05:20:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5487703 lines=11904
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5351 |
| `process_role_sample` | 5351 |
| `store_fuse_start` | 1192 |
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
| `chromeBrowserPssKb` | {'int': 5351} |
| `chromeGpuPssKb` | {'int': 5351} |
| `chromeOtherPssKb` | {'int': 5351} |
| `chromeProcesses` | {'int': 5351} |
| `chromeProfiles` | {'int': 5351} |
| `chromeRendererMaxPssKb` | {'int': 5351} |
| `chromeRendererPssKb` | {'int': 5351} |
| `chromeRenderers` | {'int': 5351} |
| `chromeTabs` | {'int': 5351} |
| `chromeTabsProbedProfiles` | {'int': 5351} |
| `chromeUtilityPssKb` | {'int': 5351} |
| `desktopPssKb` | {'int': 5351} |
| `hostPssKb` | {'int': 5351} |
| `kind` | {'str': 5351} |
| `memAvailableKb` | {'int': 5351} |
| `memTotalKb` | {'int': 5351} |
| `otherPssKb` | {'int': 5351} |
| `processes` | {'int': 5351} |
| `pssFallbackProcesses` | {'int': 5351} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5351} |
| `boundedLogPssKb` | {'int': 5351} |
| `boxNodeOtherPssKb` | {'int': 5351} |
| `cookiePersistPssKb` | {'int': 5351} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5351} |
| `execDaemonWindowProcesses` | {'int': 5351} |
| `execDaemonWindowPssKb` | {'int': 5351} |
| `kind` | {'str': 5351} |
| `playwrightServerPssKb` | {'int': 5351} |
| `playwrightWorkerPssKb` | {'int': 5351} |
| `sandHostPssKb` | {'int': 5351} |
| `sessionSyncPssKb` | {'int': 5351} |
| `supervisorPssKb` | {'int': 5351} |
| `uaGovernorPssKb` | {'int': 5351} |
| `unrecognizedNodeProcesses` | {'int': 5351} |
| `unrecognizedNodePssKb` | {'int': 5351} |
| `webBotAuthPssKb` | {'int': 5351} |
| `windowRouterPssKb` | {'int': 5351} |
| `xfcePanelPssKb` | {'int': 5351} |
| `xvfbPssKb` | {'int': 5351} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1192} |
| `kind` | {'str': 1192} |
| `source` | {'str': 1192} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5351 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
