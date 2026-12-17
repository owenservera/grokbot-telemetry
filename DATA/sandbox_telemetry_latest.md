# sandbox_telemetry_parse — 2026-12-17 22:52:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5199733 lines=11290
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5069 |
| `process_role_sample` | 5069 |
| `store_fuse_start` | 1142 |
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
| `chromeBrowserPssKb` | {'int': 5069} |
| `chromeGpuPssKb` | {'int': 5069} |
| `chromeOtherPssKb` | {'int': 5069} |
| `chromeProcesses` | {'int': 5069} |
| `chromeProfiles` | {'int': 5069} |
| `chromeRendererMaxPssKb` | {'int': 5069} |
| `chromeRendererPssKb` | {'int': 5069} |
| `chromeRenderers` | {'int': 5069} |
| `chromeTabs` | {'int': 5069} |
| `chromeTabsProbedProfiles` | {'int': 5069} |
| `chromeUtilityPssKb` | {'int': 5069} |
| `desktopPssKb` | {'int': 5069} |
| `hostPssKb` | {'int': 5069} |
| `kind` | {'str': 5069} |
| `memAvailableKb` | {'int': 5069} |
| `memTotalKb` | {'int': 5069} |
| `otherPssKb` | {'int': 5069} |
| `processes` | {'int': 5069} |
| `pssFallbackProcesses` | {'int': 5069} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5069} |
| `boundedLogPssKb` | {'int': 5069} |
| `boxNodeOtherPssKb` | {'int': 5069} |
| `cookiePersistPssKb` | {'int': 5069} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5069} |
| `execDaemonWindowProcesses` | {'int': 5069} |
| `execDaemonWindowPssKb` | {'int': 5069} |
| `kind` | {'str': 5069} |
| `playwrightServerPssKb` | {'int': 5069} |
| `playwrightWorkerPssKb` | {'int': 5069} |
| `sandHostPssKb` | {'int': 5069} |
| `sessionSyncPssKb` | {'int': 5069} |
| `supervisorPssKb` | {'int': 5069} |
| `uaGovernorPssKb` | {'int': 5069} |
| `unrecognizedNodeProcesses` | {'int': 5069} |
| `unrecognizedNodePssKb` | {'int': 5069} |
| `webBotAuthPssKb` | {'int': 5069} |
| `windowRouterPssKb` | {'int': 5069} |
| `xfcePanelPssKb` | {'int': 5069} |
| `xvfbPssKb` | {'int': 5069} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1142} |
| `kind` | {'str': 1142} |
| `source` | {'str': 1142} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5069 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
