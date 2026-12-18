# sandbox_telemetry_parse — 2026-12-19 00:05:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6274460 lines=13617
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6120 |
| `process_role_sample` | 6120 |
| `store_fuse_start` | 1367 |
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
| `chromeBrowserPssKb` | {'int': 6120} |
| `chromeGpuPssKb` | {'int': 6120} |
| `chromeOtherPssKb` | {'int': 6120} |
| `chromeProcesses` | {'int': 6120} |
| `chromeProfiles` | {'int': 6120} |
| `chromeRendererMaxPssKb` | {'int': 6120} |
| `chromeRendererPssKb` | {'int': 6120} |
| `chromeRenderers` | {'int': 6120} |
| `chromeTabs` | {'int': 6120} |
| `chromeTabsProbedProfiles` | {'int': 6120} |
| `chromeUtilityPssKb` | {'int': 6120} |
| `desktopPssKb` | {'int': 6120} |
| `hostPssKb` | {'int': 6120} |
| `kind` | {'str': 6120} |
| `memAvailableKb` | {'int': 6120} |
| `memTotalKb` | {'int': 6120} |
| `otherPssKb` | {'int': 6120} |
| `processes` | {'int': 6120} |
| `pssFallbackProcesses` | {'int': 6120} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6120} |
| `boundedLogPssKb` | {'int': 6120} |
| `boxNodeOtherPssKb` | {'int': 6120} |
| `cookiePersistPssKb` | {'int': 6120} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6120} |
| `execDaemonWindowProcesses` | {'int': 6120} |
| `execDaemonWindowPssKb` | {'int': 6120} |
| `kind` | {'str': 6120} |
| `playwrightServerPssKb` | {'int': 6120} |
| `playwrightWorkerPssKb` | {'int': 6120} |
| `sandHostPssKb` | {'int': 6120} |
| `sessionSyncPssKb` | {'int': 6120} |
| `supervisorPssKb` | {'int': 6120} |
| `uaGovernorPssKb` | {'int': 6120} |
| `unrecognizedNodeProcesses` | {'int': 6120} |
| `unrecognizedNodePssKb` | {'int': 6120} |
| `webBotAuthPssKb` | {'int': 6120} |
| `windowRouterPssKb` | {'int': 6120} |
| `xfcePanelPssKb` | {'int': 6120} |
| `xvfbPssKb` | {'int': 6120} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1367} |
| `kind` | {'str': 1367} |
| `source` | {'str': 1367} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6120 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
