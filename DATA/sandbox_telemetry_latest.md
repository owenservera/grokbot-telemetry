# sandbox_telemetry_parse — 2026-12-18 09:24:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5665469 lines=12289
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5525 |
| `process_role_sample` | 5525 |
| `store_fuse_start` | 1229 |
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
| `chromeBrowserPssKb` | {'int': 5525} |
| `chromeGpuPssKb` | {'int': 5525} |
| `chromeOtherPssKb` | {'int': 5525} |
| `chromeProcesses` | {'int': 5525} |
| `chromeProfiles` | {'int': 5525} |
| `chromeRendererMaxPssKb` | {'int': 5525} |
| `chromeRendererPssKb` | {'int': 5525} |
| `chromeRenderers` | {'int': 5525} |
| `chromeTabs` | {'int': 5525} |
| `chromeTabsProbedProfiles` | {'int': 5525} |
| `chromeUtilityPssKb` | {'int': 5525} |
| `desktopPssKb` | {'int': 5525} |
| `hostPssKb` | {'int': 5525} |
| `kind` | {'str': 5525} |
| `memAvailableKb` | {'int': 5525} |
| `memTotalKb` | {'int': 5525} |
| `otherPssKb` | {'int': 5525} |
| `processes` | {'int': 5525} |
| `pssFallbackProcesses` | {'int': 5525} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5525} |
| `boundedLogPssKb` | {'int': 5525} |
| `boxNodeOtherPssKb` | {'int': 5525} |
| `cookiePersistPssKb` | {'int': 5525} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5525} |
| `execDaemonWindowProcesses` | {'int': 5525} |
| `execDaemonWindowPssKb` | {'int': 5525} |
| `kind` | {'str': 5525} |
| `playwrightServerPssKb` | {'int': 5525} |
| `playwrightWorkerPssKb` | {'int': 5525} |
| `sandHostPssKb` | {'int': 5525} |
| `sessionSyncPssKb` | {'int': 5525} |
| `supervisorPssKb` | {'int': 5525} |
| `uaGovernorPssKb` | {'int': 5525} |
| `unrecognizedNodeProcesses` | {'int': 5525} |
| `unrecognizedNodePssKb` | {'int': 5525} |
| `webBotAuthPssKb` | {'int': 5525} |
| `windowRouterPssKb` | {'int': 5525} |
| `xfcePanelPssKb` | {'int': 5525} |
| `xvfbPssKb` | {'int': 5525} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1229} |
| `kind` | {'str': 1229} |
| `source` | {'str': 1229} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5525 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
