# sandbox_telemetry_parse — 2026-12-19 00:24:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6286825 lines=13645
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6132 |
| `process_role_sample` | 6132 |
| `store_fuse_start` | 1371 |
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
| `chromeBrowserPssKb` | {'int': 6132} |
| `chromeGpuPssKb` | {'int': 6132} |
| `chromeOtherPssKb` | {'int': 6132} |
| `chromeProcesses` | {'int': 6132} |
| `chromeProfiles` | {'int': 6132} |
| `chromeRendererMaxPssKb` | {'int': 6132} |
| `chromeRendererPssKb` | {'int': 6132} |
| `chromeRenderers` | {'int': 6132} |
| `chromeTabs` | {'int': 6132} |
| `chromeTabsProbedProfiles` | {'int': 6132} |
| `chromeUtilityPssKb` | {'int': 6132} |
| `desktopPssKb` | {'int': 6132} |
| `hostPssKb` | {'int': 6132} |
| `kind` | {'str': 6132} |
| `memAvailableKb` | {'int': 6132} |
| `memTotalKb` | {'int': 6132} |
| `otherPssKb` | {'int': 6132} |
| `processes` | {'int': 6132} |
| `pssFallbackProcesses` | {'int': 6132} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6132} |
| `boundedLogPssKb` | {'int': 6132} |
| `boxNodeOtherPssKb` | {'int': 6132} |
| `cookiePersistPssKb` | {'int': 6132} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6132} |
| `execDaemonWindowProcesses` | {'int': 6132} |
| `execDaemonWindowPssKb` | {'int': 6132} |
| `kind` | {'str': 6132} |
| `playwrightServerPssKb` | {'int': 6132} |
| `playwrightWorkerPssKb` | {'int': 6132} |
| `sandHostPssKb` | {'int': 6132} |
| `sessionSyncPssKb` | {'int': 6132} |
| `supervisorPssKb` | {'int': 6132} |
| `uaGovernorPssKb` | {'int': 6132} |
| `unrecognizedNodeProcesses` | {'int': 6132} |
| `unrecognizedNodePssKb` | {'int': 6132} |
| `webBotAuthPssKb` | {'int': 6132} |
| `windowRouterPssKb` | {'int': 6132} |
| `xfcePanelPssKb` | {'int': 6132} |
| `xvfbPssKb` | {'int': 6132} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1371} |
| `kind` | {'str': 1371} |
| `source` | {'str': 1371} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6132 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
